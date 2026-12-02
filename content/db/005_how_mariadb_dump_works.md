---
title: mariadb-dump는 DB 파일을 복사하는 것인가 — 덤프가 만들어지는 방식
type: question
tags: [question, mariadb, mariadb_dump, logical_backup, consistent_snapshot, table_lock]
draft: true
---

> 본문의 동작은 MariaDB 11.4 컨테이너에서 서버의 쿼리 로그(general log)와 덤프 파일을 직접 확인한 것만 적었다.

## 의문

`mariadb-dump`로 뜬 `db.sql`을 다른 서버에 넣는 일을 여러 번 했다. 그런데 덤프가 무엇을 하는 프로그램인지는 몰랐다. DB 파일을 읽어서 변환하는 것인가? 뜨는 동안 다른 쓰기가 들어오면 어떻게 되는가?

## 답

**DB 파일은 건드리지 않는다.** `mariadb-dump`는 일반 클라이언트처럼 서버에 접속해서 `SHOW CREATE ...`와 `SELECT`를 보내고, 받은 결과를 **다시 실행할 수 있는 SQL 문장**으로 받아 적는 프로그램이다. 그래서 덤프 파일은 "그 DB를 처음부터 다시 만드는 스크립트"다.

```mermaid
sequenceDiagram
    participant D as mariadb-dump
    participant S as MariaDB 서버
    participant F as db.sql

    D->>S: 접속 (일반 클라이언트와 같다)
    D->>S: START TRANSACTION WITH CONSISTENT SNAPSHOT
    D->>S: SHOW CREATE DATABASE
    D->>F: CREATE DATABASE ...
    loop 테이블마다
        D->>S: SHOW CREATE TABLE
        D->>F: DROP TABLE IF EXISTS / CREATE TABLE ...
        D->>S: SELECT 전체 컬럼 FROM 테이블
        D->>F: INSERT INTO ... VALUES (...),(...)
        D->>S: SHOW CREATE TRIGGER
    end
    D->>S: SHOW CREATE FUNCTION / PROCEDURE
    D->>S: SHOW CREATE TABLE (view)
    D->>F: 진짜 view 정의
    D->>F: -- Dump completed
```

## 서버에 실제로 보내는 쿼리

`--single-transaction --routines --triggers --events`로 뜰 때 서버 로그에 찍힌 쿼리를 순서대로 추린 것이다.

```sql
SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ
START TRANSACTION /*!40100 WITH CONSISTENT SNAPSHOT */
SHOW CREATE DATABASE IF NOT EXISTS `shop`
SAVEPOINT sp
SHOW FULL TABLES
show create table `member`
SELECT /*!40001 SQL_NO_CACHE */ `id`, `name` FROM `member`
SELECT TRIGGER_NAME FROM INFORMATION_SCHEMA.TRIGGERS WHERE ...
ROLLBACK TO SAVEPOINT sp
-- (테이블마다 반복)
show events
SHOW FUNCTION STATUS WHERE Db = 'shop'
SHOW CREATE FUNCTION `f1`
SHOW PROCEDURE STATUS WHERE Db = 'shop'
SHOW CREATE TABLE `v_total`
```

특별한 내부 통로가 없다. 사람이 직접 칠 수 있는 쿼리뿐이다. 그래서 서버가 SQL로 돌려줄 수 없는 것은 덤프에 들어가지 못한다.

## 덤프 파일의 구조

| 순서 | 내용 | 비고 |
|---|---|---|
| 1 | 세션 설정 저장·변경 | `FOREIGN_KEY_CHECKS=0`, `UNIQUE_CHECKS=0` — FK 순서와 무관하게 테이블을 넣기 위해서다 |
| 2 | `CREATE DATABASE IF NOT EXISTS` + `USE` | DB를 지정해 뜰 때(`--databases`, `--all-databases`) |
| 3 | 테이블마다 `DROP TABLE IF EXISTS` → `CREATE TABLE` | `AUTO_INCREMENT=4`처럼 다음 번호까지 적힌다 |
| 4 | 테이블마다 `LOCK TABLES ... WRITE` → `INSERT` → `UNLOCK TABLES` | 여러 행을 한 문장에 묶는다 |
| 5 | 트리거 | 해당 테이블의 데이터 뒤 |
| 6 | 가짜 view (`SELECT NULL AS 컬럼`) | 자리 표시 |
| 7 | 이벤트, 프로시저·함수 | |
| 8 | 진짜 view | 맨 끝 |
| 9 | 세션 설정 복원, `-- Dump completed on ...` | 이 줄이 없으면 덤프가 중간에 끊긴 것이다 |

6~8번 순서가 DB 간 참조를 푸는 방식은 [[dev/009_cross_database_view_function_dump_import_failure|여러 DB의 view와 함수가 얽힌 덤프가 import에서 실패했다]]에 정리했다.

`INSERT`는 행마다 한 문장이 아니다. 200자 컬럼의 150만 행 테이블은 320MB 파일에서 **`INSERT` 306문장**으로 나왔다. 한 문장이 약 1MB씩이다(`--net-buffer-length` 기본값 1046528).

## 뜨는 동안 들어온 쓰기는 어떻게 되는가

150만 행 테이블을 뜨는 도중(약 2초)에, 덤프 순서상 뒤에 있는 다른 테이블에 한 행을 넣어 봤다.

| 옵션 | 덤프가 서버에 거는 것 | 도중의 `INSERT` | 그 행이 덤프에 들어갔나 |
|---|---|---|---|
| (기본값) | `LOCK TABLES ... READ LOCAL` — DB 단위 | 덤프가 끝날 때까지 **2.2초 대기** | 아니오 |
| `--single-transaction` | 트랜잭션 스냅샷 (잠금 없음) | 즉시 성공 (0.1초) | 아니오 |
| `--skip-lock-tables` | 아무것도 없음 | 즉시 성공 (0.1초) | **예** |

- **기본값**은 쓰기를 막아서 일관성을 지킨다. 덤프가 긴 만큼 서비스 쓰기가 멈춘다.
- **`--single-transaction`**은 쓰기를 막지 않고, 시작 시점의 모습만 읽는다. InnoDB의 스냅샷 읽기를 쓰는 것이므로 트랜잭션을 지원하는 엔진의 테이블에만 해당한다.
- **`--skip-lock-tables`만 쓰면** 앞 테이블은 시작 시점, 뒤 테이블은 나중 시점의 모습이 한 파일에 섞인다.

### 스냅샷은 행만 지킨다

`--single-transaction`으로 뜨는 도중에 뒤 테이블에 `ALTER TABLE ... ADD COLUMN`을 실행했다.

- `ALTER`는 막히지 않고 바로 끝났다(0.09초).
- 덤프도 에러 없이 끝났다(종료 코드 0).
- 덤프 파일의 `CREATE TABLE`에는 **덤프 시작 뒤에 추가된 컬럼이 들어 있었다.**

스냅샷이 지키는 것은 행 데이터다. 테이블 정의는 그 테이블 차례가 왔을 때의 것이 적힌다. 덤프 중에는 스키마 변경을 하지 않아야 한다.

## 기본으로 들어가는 것과 아닌 것

| 대상 | 기본값 | 넣는 옵션 |
|---|---|---|
| 테이블 정의·행, view | 포함 | (`--no-data`면 행 제외) |
| 트리거 | 포함 | `--skip-triggers`로 제외 |
| 프로시저·함수 | **제외** | `--routines` |
| 이벤트 | **제외** | `--events` |
| 계정·권한 | `mysql` DB를 뜰 때만 | `--system=users` |
| DB 밖의 함수(UDF)의 라이브러리 파일 | 넣을 수 없음 | 파일을 따로 옮긴다 |

`--all-databases --ignore-database=mysql`로 뜬 파일에는 `CREATE USER`가 한 건도 없었고, 새 서버에 넣은 뒤 원본에 있던 계정은 존재하지 않았다.

## 정리

- `mariadb-dump`는 파일 복사가 아니라 **쿼리 결과를 SQL로 받아 적는 클라이언트**다. 덤프 파일은 DB를 다시 만드는 스크립트다.
- 그래서 버전·OS·CPU가 다른 서버로 옮길 수 있고, 대신 넣을 때는 모든 문장을 다시 실행해야 한다.
- 일관성은 옵션이 정한다. 기본값은 쓰기를 막고, `--single-transaction`은 막지 않고 스냅샷을 읽는다.
- 스냅샷은 행만 지킨다. 덤프 중의 스키마 변경은 그대로 섞여 들어간다.
- 프로시저·함수·이벤트·계정은 옵션을 줘야 들어간다.

## 관련 글

- [[db/006_mariadb_backup_methods|MariaDB 백업 방법 비교]] — 덤프 말고 무엇이 있고 무엇이 다른가
- [[db/007_copying_docker_db_folder_reproduces_data|DB 컨테이너 폴더를 복사하면 그대로 재현되는가]]
- [[dev/009_cross_database_view_function_dump_import_failure|여러 DB의 view와 함수가 얽힌 덤프가 import에서 실패했다]]
- [[projects/offline/checklist/001_airgapped_dev_environment_checklist|개발 환경 반입 체크리스트]] — 실제로 쓰는 덤프·import 명령
