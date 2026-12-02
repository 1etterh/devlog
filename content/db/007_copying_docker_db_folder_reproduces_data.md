---
title: DB 컨테이너를 띄운 폴더를 복사하면 스키마와 행이 그대로 재현되는가
type: question
tags: [question, mariadb, docker, docker_compose, bind_mount, named_volume, cold_backup, crash_recovery]
draft: true
---

> 본문의 결과는 MariaDB 11.4 컨테이너와 Docker Compose로 직접 복사해 확인한 것만 적었다. 한 대의 PC 안에서 한 실험이다. CPU 아키텍처가 다른 서버로 옮기는 경우는 확인하지 않았다.

## 의문

`docker-compose.yml`이 있는 폴더에서 DB 컨테이너를 띄워 쓰고 있다. 이 폴더를 통째로 복사해 다른 곳에서 띄우면 테이블과 행이 똑같이 나오는가? 덤프 없이 폴더 복사만으로 옮겨도 되는가?

## 답

**세 조건이 맞으면 완전히 같다.** 데이터가 그 폴더 안에 있고(bind mount), 컨테이너를 멈춘 뒤에 복사하고, 같은 버전의 이미지로 띄울 때다. 하나라도 어긋나면 결과가 달라진다.

| 조건 | 결과 |
|---|---|
| bind mount + 멈추고 복사 + 같은 버전 | **완전히 같다** |
| bind mount + 도는 중에 복사 | 띄워질 수도, **아예 안 뜰 수도 있다** |
| named volume | 폴더에 데이터가 없다. **빈 DB가 새로 만들어진다** |
| 더 높은 버전의 이미지로 띄움 | 같다 (업그레이드 안내가 뜬다) |
| 더 낮은 버전의 이미지로 띄움 | 서버는 뜨지만 **쓸 수 없다** |

```mermaid
flowchart TD
    A["폴더를 복사한다"] --> B{"데이터가 폴더 안에 있나<br/>(./data 같은 bind mount)"}
    B -- "아니오 (named volume)" --> X1["데이터는 복사되지 않았다<br/>새 빈 DB가 만들어진다"]
    B -- "예" --> C{"컨테이너를 멈추고 복사했나"}
    C -- "아니오" --> X2["복구되거나, 뜨지 않는다<br/>결과를 보장할 수 없다"]
    C -- "예" --> D{"같은 버전의 이미지인가"}
    D -- "더 낮다" --> X3["쓸 수 없다"]
    D -- "같거나 높다" --> OK["스키마·행·계정까지 같다"]
```

## 1. 멈추고 복사하면 완전히 같다

데이터 폴더를 `./data:/var/lib/mysql`로 연결한 구성이다. 컨테이너를 정상 종료하고(`Shutdown complete` 확인) 폴더를 통째로 복사해 다른 이름의 폴더에서 띄웠다.

| 비교 항목 | 결과 |
|---|---|
| 테이블·view·함수 목록과 정의 | 같다 |
| 행 수, `CHECKSUM TABLE` 값 | 같다 |
| `AUTO_INCREMENT` 다음 번호 | 같다 (행을 지워 번호가 건너뛴 상태 그대로) |
| 계정 목록 | 같다 |

데이터 폴더 안에 서버의 모든 상태가 있기 때문이다. 이것이 [[db/006_mariadb_backup_methods|백업 방법 비교]]의 "오프라인 물리 백업"이다.

### 따라오지 않는 것 — 환경 변수와 초기화 스크립트

복사한 폴더에서 `MARIADB_ROOT_PASSWORD`를 다른 값으로 바꾸고, 초기화 스크립트(`/docker-entrypoint-initdb.d`)도 다른 내용으로 바꿔서 띄웠다.

| 바꾼 것 | 결과 |
|---|---|
| root 비밀번호 환경 변수 | 무시됐다. 새 값으로는 `Access denied`, **원래 비밀번호로만 접속된다** |
| 초기화 스크립트 | 실행되지 않았다 |

이 둘은 **데이터 폴더가 비어 있을 때 한 번만** 적용된다. 이미 데이터가 있으면 컨테이너는 그것을 그대로 연다.

## 2. 도는 중에 복사하면 운에 달린다

쓰기 트랜잭션이 계속 들어오는 중에 폴더를 복사했다.

| 복사 방식 | 횟수 | 결과 |
|---|---|---|
| 한 번에 복사 (240MB, 1초 안팎) | 5회 | 5회 모두 띄워졌다. 로그에 `Starting crash recovery`가 찍혔고, `CHECK TABLE`은 정상, 한 트랜잭션으로 함께 바뀌는 두 테이블의 값도 서로 맞았다 |
| 시스템 파일을 먼저, 테이블 파일을 4초 뒤에 복사 | 1회 | **띄워지지 않았다** |

실패한 경우의 로그다.

```
[ERROR] InnoDB: Unable to apply log to corrupted page 704 in file ./shop/big.ibd
[ERROR] InnoDB: Your database may be corrupt or you may have copied
        the InnoDB tablespace but not the ib_logfile0.
[ERROR] Plugin 'InnoDB' registration as a STORAGE ENGINE failed.
```

- 복사가 순식간에 끝나면 "전원이 갑자기 꺼진 서버"와 비슷한 상태가 되고, InnoDB가 redo 로그로 스스로 복구한다.
- 복사가 길어지면 **파일마다 찍힌 시점이 달라진다.** redo 로그는 앞 시점, 테이블 파일은 뒤 시점이면 로그로 맞출 수 없다.
- 두 번째 실험은 큰 데이터를 복사할 때 생기는 시차를 일부러 만든 것이다. 실제로는 데이터가 클수록 복사가 길어지므로 이쪽에 가까워진다.
- 띄워진 다섯 개도 서로 다른 시점의 데이터였다. 어느 시점이 잡힐지는 고를 수 없다.

도는 서버에서 파일을 떠야 한다면 `mariadb-backup`을 쓴다. 복사하는 동안의 redo 로그를 함께 가져가 한 시점으로 맞춰 준다.

## 3. named volume이면 폴더에 데이터가 없다

```yaml
volumes:
  - dbdata:/var/lib/mysql   # 폴더가 아니라 Docker가 관리하는 볼륨
```

이 구성에서 프로젝트 폴더에는 `docker-compose.yml`과 초기화 스크립트뿐이다. 볼륨의 실제 이름은 **`폴더이름_볼륨이름`**으로 정해진다.

| 복사한 폴더 | 붙는 볼륨 | 결과 |
|---|---|---|
| 이름이 다른 폴더 (`nv` → `nv2`) | 새 볼륨 `nv2_dbdata` | 빈 DB에 초기화 스크립트가 다시 실행됐다. **나중에 넣은 행은 없다** |
| 다른 경로의 같은 이름 폴더 (`other/nv`) | 기존 볼륨 `nv_dbdata` | 원본과 같은 데이터가 보인다. 복사본이 아니라 **같은 볼륨을 함께 쓰는 것**이다 |

첫 번째는 "띄워지긴 하는데 데이터가 초기 상태"라서 복사가 된 것처럼 보이기 쉽다. 두 번째는 같은 PC 안에서만 생기는 일이다.

## 4. 버전이 다르면

멈추고 복사한 11.4의 데이터 폴더를 다른 버전의 이미지로 띄웠다.

| 이미지 | 결과 |
|---|---|
| 11.8 (더 높다) | 띄워졌고 비교 항목이 모두 같았다. 로그에 업그레이드가 필요하지만 `MARIADB_AUTO_UPGRADE` 설정이 없어 건너뛴다는 안내가 찍혔다 |
| 10.11 (더 낮다) | 서버는 떴지만 `InnoDB: The change buffer is corrupted or has been removed on upgrade to MariaDB 11.0 or later` 에러가 찍혔고, root로 접속해도 조회가 권한 에러(`1142`)로 거부됐다 |

데이터 파일의 형식은 버전에 묶여 있다. 버전을 넘어 옮길 때는 파일이 아니라 SQL로 옮긴다([[db/005_how_mariadb_dump_works|mariadb-dump가 만들어지는 방식]]).

## 폴더 복사로 옮길 때 확인할 것

- [ ] `docker-compose.yml`에서 데이터 경로가 `./폴더:/var/lib/mysql` 형태인지 (볼륨 이름이면 폴더에 데이터가 없다)
- [ ] 컨테이너를 멈춘 뒤에 복사했는지 (로그의 `Shutdown complete`)
- [ ] 띄울 이미지 태그가 원본과 같은지 (`latest`처럼 움직이는 태그가 아닌지)
- [ ] 비밀번호는 원본의 것을 쓴다 (환경 변수를 바꿔도 적용되지 않는다)

## 정리

- 폴더 복사가 통하는 것은 **데이터가 그 폴더 안에 있을 때**뿐이다. named volume이면 빈 DB가 새로 만들어진다.
- 멈추고 복사하면 스키마·행·`AUTO_INCREMENT`·계정까지 같다.
- 도는 중의 복사는 짧을 때는 복구됐지만, 파일 사이에 시차가 생기자 뜨지 않았다. 보장되는 방법이 아니다.
- 환경 변수와 초기화 스크립트는 빈 데이터 폴더에만 적용된다.
- 더 낮은 버전으로는 열 수 없다.

## 관련 글

- [[db/005_how_mariadb_dump_works|mariadb-dump는 DB 파일을 복사하는 것인가]]
- [[db/006_mariadb_backup_methods|MariaDB 백업 방법 비교]]
- [[projects/offline/checklist/002_airgapped_deploy_checklist|배포 체크리스트]] — DB 볼륨이 남아 초기화 SQL이 실행되지 않는 경우
