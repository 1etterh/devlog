---
title: 여러 DB의 view와 함수가 얽힌 스키마 덤프가 import에서 계속 실패했다 — 기록 없이 원인 좁히기
type: debug
tags: [debug, mariadb, mariadb_dump, schema_migration, view, stored_function, udf, airgapped]
draft: true
---

> **상태: 원인 추정**
> 외부와 단절된 환경에서 겪은 일이라 에러 메시지 기록이 남아 있지 않다. 아래는 기억나는 상황에서 출발해 MariaDB의 덤프·import 동작으로 원인을 좁힌 과정이다. 본문의 동작은 MariaDB 11.4 컨테이너에 작은 스키마를 만들어 재현해 확인한 것만 적었다. 확인하지 못한 부분은 그렇다고 표시했다.

## 상황

스키마만 다른 서버로 옮기는 작업이었다. 전체 DB를 **한 파일로**, 프로시저·함수·트리거·이벤트까지 포함해서 떴다.

```bash
mariadb-dump --all-databases --ignore-database=mysql \
  --single-transaction --events --routines --triggers \
  --insert-ignore --no-data > db.sql
```

이 파일을 대상 서버에 넣는데 import가 계속 실패했다.

- DB가 여러 개였고, view들이 DB를 넘나들며 서로를 참조하고 있었다.
- view가 다른 DB의 함수도 참조했다. 예를 들면 `db1.view1`이 `db2`의 함수를 쓰는데, 덤프에서는 `db1`이 먼저 만들어진다.
- 원본 서버는 암호화 함수를 DB 밖(별도 컨테이너)의 것으로 쓰고 있었고, 대상 서버에는 그것이 없었다.
- 에러를 넘기려고 import에 `-f`(`--force`)를 붙이는 것을 고민했다.

당시에는 "참조가 복잡해서 만드는 순서가 꼬였다"고 생각했다.

## 재현용 스키마

같은 모양을 가장 작게 만들었다. view가 DB를 건너 테이블·view·함수를 참조하고, 그 참조가 양방향이다.

```sql
CREATE TABLE db1.t1 (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE db2.t2 (id INT PRIMARY KEY, secret VARCHAR(50));
CREATE FUNCTION db2.func1(s VARCHAR(50)) RETURNS VARCHAR(50) DETERMINISTIC RETURN UPPER(s);
CREATE PROCEDURE db2.proc1() SELECT * FROM db1.view1;

CREATE VIEW db2.view2 AS SELECT id, name FROM db1.t1;
CREATE VIEW db1.view1 AS
  SELECT t2.id, db2.func1(t2.secret) AS enc, v2.name
  FROM db2.t2 t2 JOIN db2.view2 v2 ON v2.id = t2.id;
CREATE VIEW db2.view3 AS SELECT id, enc FROM db1.view1;
```

```mermaid
flowchart LR
    subgraph db1
        t1[t1]
        view1[view1]
    end
    subgraph db2
        t2[t2]
        func1["func1()"]
        view2[view2]
        view3[view3]
    end
    view1 --> t2
    view1 --> func1
    view1 --> view2
    view2 --> t1
    view3 --> view1
```

## 1. 만드는 순서는 원인이 아니다

위 명령으로 뜬 파일의 구획 순서는 이랬다.

```
[db1] 테이블 → 가짜 view → 이벤트 → 프로시저·함수
[db2] 테이블 → 가짜 view → 이벤트 → 프로시저·함수
[db1] 진짜 view
[db2] 진짜 view
```

"가짜 view"는 컬럼 이름만 같은 자리 표시다.

```sql
CREATE VIEW `view1` AS SELECT NULL AS `id`, NULL AS `enc`, NULL AS `name`;
```

`db1`이 먼저 만들어지는 것은 맞다. 그런데 그때의 `view1`은 가짜라서 아무것도 참조하지 않는다. 함수를 부르는 진짜 `view1`은 모든 DB의 테이블·가짜 view·함수가 만들어진 뒤에 온다. 이 파일은 빈 서버에 에러 없이 들어갔고(종료 코드 0), view 조회도 정상이었다.

참조 방향별로 정리하면, 만드는 순서를 타는 것은 view뿐이고 덤프가 그것을 스스로 푼다.

| 참조 방향 | 만들 때 대상이 있어야 하나 | 덤프가 푸는 방법 |
|---|---|---|
| view → 테이블·view | 예 (`1146`) | 가짜 view를 먼저 만든다 |
| view → 함수 | 예 (`1305`) | 함수를 진짜 view보다 먼저 만든다 |
| 프로시저·함수 → 무엇이든 | 아니오 | 본문은 만들 때 참조 대상을 확인하지 않는다 |

마지막 줄도 확인했다. `db1.view1`이 없는 상태에서 그것을 조회하는 `db2.proc1`은 문제없이 만들어졌다. 그리고 view는 프로시저를 부를 수 없다. view 안에서 쓸 수 있는 것은 함수뿐이므로, "view가 참조하던 프로시저"라는 기억은 함수였을 것이다.

view가 DB를 넘나들며 복잡하게 얽혀 있다는 것만으로는 import가 실패하지 않는다.

## 2. 대상 서버에 함수가 없으면 에러가 번진다

그렇다면 남는 것은 "진짜 view를 만드는 시점에 대상 서버에 없는 것"이다. 같은 스키마에서 함수 정의만 빠진 덤프를 만들어 빈 서버에 넣어 봤다.

```
ERROR 1305 (42000): FUNCTION db2.func1 does not exist
```

`-f`를 붙여 끝까지 돌리고, 같은 파일을 반복해서 넣으면 이렇게 된다.

```
1회차  ERROR 1305: FUNCTION db2.func1 does not exist
       ERROR 1146: Table 'db1.view1' doesn't exist
2회차  (같은 2건)
3회차  (같은 2건)
```

- **없는 것은 함수 하나인데 에러는 2건이다.** 함수를 쓰는 `db1.view1`이 실패하고, 그 view를 참조하는 `db2.view3`이 따라서 실패한다.
- **따라서 난 에러는 `1305`가 아니라 `1146 Table doesn't exist`다.** 함수와 무관해 보이고, 다른 DB의 view를 못 찾았다는 모양이라 순서 문제처럼 읽힌다.
- **몇 번을 반복해도 줄지 않는다.** 없는 것은 다시 넣어도 없기 때문이다.

view가 한 겹 더 쌓이면 따라서 나는 에러의 모양이 달라진다. DB를 셋으로 늘려, 없는 함수를 쓰는 `db2.viewx` 위에 `db1.b`를, 그 위에 `db3.c`를 올렸다.

```
ERROR 1305: FUNCTION ext.enc does not exist                        ← db2.viewx 생성
ERROR 1356: View 'db1.b' references invalid table(s) or column(s)
            or function(s) or definer/invoker of view lack rights
            to use them                                            ← db3.c 생성
```

- **`db1.b`는 에러 없이 만들어진다.** 그 시점에는 `db2.viewx`가 가짜로 존재하기 때문이다. 그 뒤 `db2.viewx`의 진짜 정의가 실패하면서 가짜까지 지워지고, `db1.b`는 만들어진 채로 깨진다.
- **그 위의 `db3.c`는 `1356`으로 실패한다.** 메시지에 table과 function이 함께 나오고 다른 DB의 view 이름이 찍혀서, 원인이 그 view나 어떤 함수에 있는 것처럼 읽힌다.
- **함수 생성은 이 과정에서 실패하지 않는다.** 본문이 없는 테이블·view를 읽는 함수도, 그 함수를 쓰는 view도 에러 없이 만들어졌다. 에러는 import가 끝난 뒤 호출할 때 난다(`1146 Table 'db2.viewx' doesn't exist`).

## 3. 그 함수는 덤프에 들어갈 수 없었다

`--routines`는 DB 안에 SQL로 정의된 프로시저·함수를 덤프에 넣는다. DB 밖에서 제공되는 함수는 대상이 아니다. 함수는 사는 곳에 따라 셋으로 나뉜다.

| | stored function | UDF | 내장 함수 |
|---|---|---|---|
| 정의 위치 | DB 안 (SQL 본문) | 서버 파일시스템의 라이브러리 파일 + `mysql.func`의 등록 정보 | 서버 프로그램 자체 |
| 소속 | 특정 DB (`db2.func1`) | 서버 전체 | 서버 전체 |
| 덤프에 들어가나 | `--routines`를 주면 | 파일은 들어가지 않는다. 등록 정보도 `mysql` DB를 빼고 뜨면 빠진다 | 해당 없음 |
| 옮기는 방법 | 덤프 | 파일 복사 + 등록문 실행 (`--system=udfs`로 등록문을 뜰 수 있다) | 서버 버전을 맞춘다 |

원본의 암호화 함수가 DB 밖의 것이었다면 `db.sql`에는 처음부터 없었고, 대상 서버에도 없었다. 덤프 옵션이나 import 순서로는 해결되지 않는 종류의 문제다.

여기에는 확인하지 못한 것이 둘 있다. 그 함수가 정확히 어떤 형태였는지(UDF였는지)는 기록이 없어 알 수 없다. 그리고 UDF는 재현 환경에 넣지 못해서, "대상 서버에 없을 때의 동작"은 2번의 stored function 결과로 대신했다.

## 4. `-f`를 붙이면 원인이 가려진다

`-f`는 에러를 고치지 않고 실패한 문장만 건너뛴다. 확인한 동작은 이렇다.

| 상황 | 결과 |
|---|---|
| 에러가 있어도 | **종료 코드가 0**이다. 스크립트의 `&&`나 `set -e`로는 실패를 알 수 없다 |
| `CREATE TABLE` 실패 | 덤프가 바로 앞에 `DROP TABLE IF EXISTS`를 두므로, 대상에 있던 기존 테이블이 지워진 채 남는다 (`-f` 없이도 첫 실패 테이블은 지워진다) |
| `USE db` 실패 | 이후 문장이 **직전에 선택된 DB에서** 실행된다. 같은 이름의 테이블이 있으면 그것이 교체된다 |

`-f`가 없다고 롤백되는 것은 아니다. 클라이언트가 첫 에러에서 **멈출 뿐**이고, 그때까지 실행된 문장은 그대로 남는다. `CREATE`·`DROP` 같은 DDL은 실행되는 즉시 확정되어 되돌릴 수 없기 때문이다. 두 경우의 차이는 "저장 대 롤백"이 아니라 "계속 대 멈춤"이다.

| | `-f` 없음 | `-f` 있음 |
|---|---|---|
| 에러 전까지 실행된 문장 | 남는다 | 남는다 |
| 에러 뒤의 문장 | 실행 안 됨 (거기서 멈춤) | 계속 실행됨 |
| 종료 코드 | 1 | 0 |

`-f` 없이 멈췄을 때의 함정도 하나 있다. 뒤쪽 DB의 진짜 view가 실행되지 않으므로 **가짜 view가 진짜처럼 남는다.** 목록에는 view로 보이고, 조회하면 에러 없이 `NULL`만 돌려준다.

## 추정한 원인

```mermaid
flowchart TD
    A["대상 서버에 암호화 함수가 없다<br/>(덤프에 들어갈 수 없는 것)"] --> B["그 함수를 쓰는 view 생성 실패<br/>1305 FUNCTION does not exist"]
    B --> C["그 view를 참조하는 다른 DB의 view 생성 실패<br/>1146 Table doesn't exist<br/>1356 references invalid table(s) or function(s)"]
    C --> D["에러 목록: 여러 DB의 view가 서로를 못 찾는다"]
    D --> E["순서 문제로 읽는다"]
    E --> F["다시 넣어도 에러가 줄지 않는다"]
    F --> G["계속 실패했다는 기억"]
```

- 한 파일로 뜬 덤프에서는 순서 문제가 생기지 않는다(1번).
- 대상 서버에 없던 것은 암호화 함수다. 덤프에 들어갈 수 없는 것이었다(3번).
- 없는 함수 하나가 만드는 에러의 대부분은 `1305`가 아니라 `1146`과 `1356`이다(2번). 암호화 함수를 쓰는 view가 여럿이고 그 위에 다른 view가 쌓여 있었다면, 에러 목록은 순서가 꼬인 것과 구별하기 어렵다.

에러 메시지를 기억하지 못하므로 이것은 확인된 결론이 아니라, 기억나는 상황과 확인한 동작이 맞아떨어지는 설명이다.

## 다음에 같은 일을 만나면

| 순서 | 확인 | 판별 |
|---|---|---|
| 1 | 원본에서 `SELECT * FROM mysql.func` | 행이 있으면 덤프에 들어가지 않는 함수를 쓰고 있다 → 라이브러리 파일과 등록문을 따로 가져간다 |
| 2 | `-f` 없이 import해서 첫 에러 확인 | 첫 에러가 원인이다. `1305`면 없는 함수의 이름이 그대로 나온다 |
| 3 | import 후 `SHOW CREATE VIEW` | 정의가 `select NULL AS ...`이면 가짜 view가 남은 것이다 |
| 4 | import 후 view마다 `CHECK TABLE db.view` | `Corrupt`면 만들어지긴 했지만 깨진 view다. 함수 본문 안의 문제는 잡지 못한다 |

`-f`는 에러를 한꺼번에 모으는 진단 용도로만 쓰고, 원인을 고친 뒤에는 빈 서버(새 컨테이너·새 볼륨)에 `-f` 없이 다시 넣는다. 실패하면 통째로 버리고 다시 넣는 것이 사실상의 롤백이다.

## 정리

- 한 번에 뜬 덤프는 가짜 view와 "함수 먼저, 진짜 view는 맨 끝" 순서로 DB 간 참조를 스스로 푼다. 참조가 복잡하다는 것만으로는 실패하지 않는다.
- SQL 덤프에는 DB 안에 SQL로 정의된 것만 들어간다. DB 밖에서 제공되는 함수는 따로 옮겨야 한다.
- 없는 함수 하나의 에러는 `1146 Table doesn't exist`나 `1356 references invalid table(s) or function(s)`로 번진다. 에러 목록의 건수가 아니라 **첫 에러**를 본다.
- 에러 없이 만들어진 view도 깨져 있을 수 있다. 만들 때는 가짜 view가 있었고, 그 가짜가 나중에 지워진 경우다.
- `-f`를 붙인 import는 종료 코드가 0이고, `-f` 없이 멈춘 import는 가짜 view를 남긴다. 어느 쪽이든 롤백은 없다.

## 관련 글

- [[db/005_how_mariadb_dump_works|mariadb-dump는 DB 파일을 복사하는 것인가]] — 덤프가 서버에 보내는 쿼리와 파일 구조
- [[db/006_mariadb_backup_methods|MariaDB 백업 방법 비교]] — 덤프·물리 백업·바이너리 로그
- [[db/007_copying_docker_db_folder_reproduces_data|DB 컨테이너 폴더를 복사하면 그대로 재현되는가]]

- [[projects/offline/checklist/001_airgapped_dev_environment_checklist|개발 환경 반입 체크리스트]] — 덤프·import 명령과 옵션
