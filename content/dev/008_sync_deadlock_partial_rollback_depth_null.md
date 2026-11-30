---
title: 동기화 직후 신규 조직의 depth만 NULL — 삼켜진 데드락과 어긋난 인메모리 맵
type: debug
tags: [debug, deadlock, transaction_rollback, exception_handling, stored_procedure, recursive_cte, jpa, mybatis, mariadb]
draft: true
---

> **상태: 원인 미확정 (가설 단계)**
> 현장 환경에서 재현·검증하기 전이다. 아래는 증상과 코드, 프로시저를 근거로 후보를 하나씩 지워 가며 좁힌 추론 과정이다. 검증 후 결론 섹션을 갱신한다.

## 증상

외부 시스템의 조직 데이터를 일괄 반영(upsert)하는 동기화 API가 있다. 동기화가 끝나면 저장 프로시저를 호출해서 조직 트리의 파생 컬럼(`id_path`, `name_path`, `depth`, `is_leaf`)을 재귀 CTE로 다시 계산한다.

- 동기화 자체는 **에러 없이 정상 종료**됐다.
- 그런데 이후 조직을 조회하면 **새로 추가된 조직 일부의 `depth`가 NULL**이라서, 조회 코드의 `int level = group.getDepth()` 같은 언박싱에서 에러가 났다.
- **동기화를 한 번 더 실행하면** depth가 채워지고 조회도 정상이 됐다.
- 개발 환경에서는 재현되지 않았고, 운영(폐쇄망) 환경에서만 발생했다.

처음에는 프로시저 호출 플래그에서 "사용자 수 재계산" 비트를 빼자 정상화된 것처럼 보였다. 그래서 그 비트가 원인이라고 생각했다.

## 구조

동기화 서비스는 하나의 트랜잭션 안에서 항목을 부모 먼저 순서로 정렬해 처리한다. 상위 조직은 인메모리 맵(`orgId → 조직`)에서 찾고, 못 찾으면 최상위 조직을 대신 상위로 지정한다. 항목마다 생긴 예외는 잡아서 실패 목록에 넣고 다음 항목으로 넘어간다.

```java
@Transactional
public SyncResult sync(List<Item> items) {
    Map<String, Org> existing = loadExisting(items);        // 인메모리 맵
    for (Item item : topologicalSort(items)) {
        try {
            Org upper = existing.getOrDefault(item.upperOrgId(), ROOT);
            if (existing.get(item.orgId()) == null) {
                insert(item, upper.getId());                 // 내부에서 save → CALL 트리 재계산
                existing.put(item.orgId(), reload(item));    // 이후 자식이 참조
            } else if (changed(...)) {
                update(...);                                 // 내부에서 save → CALL 트리 재계산
            }
        } catch (Exception e) {
            log.warn("item failed", e);                      // ← 예외를 삼키고 계속
            result.addFailure(...);
        }
    }
    callRefreshTree();                                       // 마지막에 한 번 더
    return result;
}
```

프로시저의 트리 재계산 부분을 요약하면 다음과 같다.

```sql
UPDATE org a
INNER JOIN (
  WITH RECURSIVE cte AS (
    SELECT id, parent_id, CONCAT('/', id, '/') AS id_path, 1 AS depth, ...
    FROM org
    WHERE status IN ('A','S') AND parent_id = 0          -- 루트에서 시작
    UNION ALL
    SELECT g.id, g.parent_id, CONCAT(c.id_path, g.id, '/'), c.depth + 1, ...
    FROM org g JOIN cte c ON c.id = g.parent_id          -- 아래로 내려감
    WHERE g.status IN ('A','S')
  )
  SELECT * FROM cte
) b ON a.id = b.id AND (IFNULL(a.depth, -1) <> b.depth OR ...)
SET a.depth = b.depth, a.id_path = b.id_path, ...;
```

두 가지 성질이 중요하다.

1. 이 UPDATE는 **루트에서 시작해 `parent_id`를 따라 내려가며 닿는 행만** 갱신한다. 닿지 않는 행은 에러 없이 조용히 건너뛴다.
2. 조직 테이블의 **거의 모든 행을 대상으로 하는 UPDATE**다. 그런데 이것을 항목마다 한 번씩, 하나의 긴 트랜잭션 안에서 반복 호출한다.

## 추적: 후보를 하나씩 지우기

### 1. 플래그가 원인인가? → 아니다

플래그 비트의 의미는 `기본(1) | 사용자 수(2) | 일괄(4)`였다. 프로시저 전문을 확인하니 **사용자 수 블록 전체가 주석 처리**돼 있었다.

| 블록 | 플래그 3 | 플래그 1 |
|---|---|---|
| 일괄 (`& 4`) | 0이라 건너뜀 | 0이라 건너뜀 |
| 기본 (`& 1`) | 실행 | 실행 |
| 사용자 수 | 주석 | 주석 |

MariaDB/MySQL에서는 `&`가 `>`보다 먼저 계산되므로 `_flag & _flag_basic > 0`도 의도대로 해석된다. 따라서 **플래그 1과 3은 완전히 같은 경로를 탄다.** "플래그를 바꾸니 고쳐졌다"는 사실 "고친 뒤 다시 실행하니 고쳐졌다"였다.

다시 실행만 해도 고쳐지는 이유는 UPDATE 조건에 있다. 조건에 `IFNULL(a.depth, -1) <> b.depth`가 들어 있어서, 프로시저가 올바른 데이터를 보고 한 번만 다시 돌면 NULL이 채워진다.

### 2. JPA가 depth를 NULL로 덮어썼나? → 아니다

엔티티에서 파생 컬럼은 `@Column(insertable = false, updatable = false)`로 매핑돼 있고 `@DynamicUpdate`도 붙어 있다. JPA는 이 컬럼을 쓰지 않는다.

### 3. 커밋 전이라 프로시저가 새 행을 못 봤나? → 아니다

처음에 세운 가설은 "커밋되지 않은 신규 행의 depth를 계산하지 못했다"였다. 하지만 **트랜잭션은 자기가 넣은 행을 커밋 전에도 항상 본다.** 격리 수준과 상관없다.

- JPA와 MyBatis는 같은 `@Primary` DataSource를 쓴다.
- `JpaTransactionManager`가 JDBC 커넥션을 스레드에 묶어 두고, MyBatis(`SpringManagedTransaction`)도 그 커넥션을 그대로 가져다 쓴다.
- 실제로 프로시저 호출 직전에 SELECT해 보니 새 행이 들어가 있었다.

### 4. JPA 쓰기 지연 때문에 프로시저가 변경 전 값을 봤나? → 이 경우는 해당 없음

JPA와 MyBatis를 섞어 쓸 때 흔히 생기는 함정이 있다.

| JPA 작업 | SQL이 DB로 가는 시점 | 같은 커넥션의 프로시저가 보는 값 |
|---|---|---|
| 신규 엔티티 `save` (IDENTITY 전략) | **즉시** INSERT | 최신 값 |
| 분리된 엔티티 `save` = `merge` | flush 시점 | **변경 전 값** |
| 관리 중인 엔티티 setter 수정 | flush 시점 | **변경 전 값** |

Hibernate는 JPQL 실행 전에만 자동으로 flush한다. **MyBatis로 직접 부르는 CALL은 flush를 일으키지 않는다.** 그래서 "insert 후 setter로 상위를 바꾸고 프로시저를 부르는" 코드라면 프로시저는 변경 전 상위를 보게 된다.

하지만 이 코드는 상위를 **insert 전에** 결정한다. 맵에서 찾거나, 못 찾으면 최상위 조직으로 정한다. 신규 행은 처음부터 올바른 상위와 `status = 'A'`로 즉시 INSERT된다. 이 함정은 원인이 아니다. 다만 이후 수정을 대비해 프로시저 호출 전 `flush()`는 넣어 두는 편이 안전하다.

### 5. 최상위 조직이 루트가 아닌가? → 정상 루트였다

대체 상위로 쓰는 최상위 조직은 `parent_id = 0`이고 `status = 'A'`인 정상 루트였다.

### 6. 정적 분석으로는 depth가 NULL이 될 수 없다

여기까지 오면 **코드 흐름만으로는** 신규 행이 프로시저 시점에 보이고, 루트에도 닿아야 한다. 그런데도 NULL이라면 원인은 실행 중에 일어난 **동적인 사건**이다.

## 유력 가설: 데드락으로 트랜잭션 전체가 롤백됐는데, 그 예외를 삼키고 계속 진행했다

MariaDB(InnoDB)에서 에러가 났을 때 롤백되는 범위는 에러 종류에 따라 다르다.

| 에러 | 롤백 범위 |
|---|---|
| 일반 SQL 에러 (제약 위반, 문법 등) | **해당 문장만** |
| 락 대기 타임아웃 (`innodb_rollback_on_timeout = OFF`, 기본값) | 해당 문장만 |
| 락 대기 타임아웃 (`innodb_rollback_on_timeout = ON`) | **트랜잭션 전체** |
| **데드락** | **트랜잭션 전체** |

트랜잭션 전체가 롤백돼도 애플리케이션은 그 사실을 예외로만 전달받는다. 그런데 **항목별 catch가 그 예외를 삼키면, DB 상태와 인메모리 맵이 어긋난 채로 루프가 계속된다.**

```mermaid
sequenceDiagram
    participant S as 동기화 루프
    participant Map as 인메모리 맵
    participant DB as DB

    S->>DB: INSERT 부모 P (id=101)
    S->>Map: put(P → 101)
    S->>DB: CALL 트리 재계산 (다음 항목)
    Note over DB: 동시 요청과 데드락 발생<br/>→ 트랜잭션 전체 롤백 (P도 사라짐)
    DB-->>S: Deadlock 예외
    Note over S: catch → log.warn → 계속
    S->>Map: get(P) → 101 (이미 없는 행)
    S->>DB: INSERT 자식 C (parent_id=101)
    S->>DB: CALL 트리 재계산
    Note over DB: C는 루트에서 닿지 않음 → depth 제외
    S->>DB: commit (롤백 이후 작업만 반영)
```

롤백 뒤의 문장들은 같은 커넥션에서 새로 시작된 트랜잭션으로 실행되고, 마지막에 정상적으로 커밋된다. 그 결과는 다음과 같다.

- 롤백 이전에 넣은 조직은 **사라진다.**
- 롤백 이후에 넣은 조직 중 사라진 부모를 가리키는 것은 **존재하지 않는 `parent_id`를 가진 고아**가 되고, depth는 NULL로 남는다.
- 재동기화하면 사라진 부모를 찾지 못하므로 새로 insert된다. 고아 자식은 상위가 바뀌어 update되고, 이제 루트에 닿으므로 depth가 채워진다.

| 관찰한 사실 | 이 가설로 설명되는가 |
|---|---|
| 동기화는 에러 없이 끝남 | 예. 항목별 catch가 예외를 삼킴 |
| 새 조직 일부만 depth NULL | 예. 사라진 부모를 가리키는 신규 자식만 해당 |
| 재동기화하면 정상 | 예. 부모가 다시 생기고 자식 상위가 바뀜 |
| 운영 환경에서만 발생 | 예. 동시 요청과 부하는 운영 환경에서만 생김 |
| 플래그 변경으로 고쳐진 것처럼 보임 | 예. 실제로는 재실행 효과 |

데드락이 일어나기 쉬운 이유는 구조에 있다. 하나의 긴 트랜잭션이 **테이블 거의 전체를 UPDATE하는 프로시저를 항목 수만큼 반복**해서 락을 잔뜩 쥐고 있다. 그 사이 다른 요청(분할 전송된 동기화, 다른 서버 인스턴스, 스케줄러, 관리자 화면의 조직 수정)이 같은 프로시저를 부르면 서로 다른 순서로 락을 잡게 된다.

## 검증 계획 (미실시)

재동기화로 데이터가 고쳐졌어도 흔적은 남는다.

1. **애플리케이션 로그**: 항목 실패 로그(`item failed`)와 같은 시각에 `Deadlock found` 또는 `Lock wait timeout exceeded`가 있는지, 같은 시간대에 동기화 요청이 여러 건 동시에 들어왔는지 본다.
2. **부모가 자식보다 늦게 생성된 흔적**: 위상 정렬로 부모를 먼저 insert하므로, 정상 흐름에서는 부모 id가 항상 더 작다. 그래서 **역전(부모 id > 자식 id)이 남아 있다면** 부모가 한 번 롤백됐다가 재동기화 때 다시 생성됐다는 강한 증거가 된다. 나중에 조직을 새 부서 밑으로 옮긴 경우에도 정상적으로 역전이 생기므로, 첫 동기화 시각 근처에 생성된 행으로 범위를 좁힌다.
   ```sql
   SELECT c.id AS child, c.reg_dt AS child_reg, p.id AS parent, p.reg_dt AS parent_reg
   FROM org c JOIN org p ON p.id = c.parent_id
   WHERE p.id > c.id
     AND c.reg_dt BETWEEN '<첫 동기화 시작>' AND '<첫 동기화 종료>';
   -- parent_reg가 재동기화 시각과 일치하면 거의 확정
   ```
3. **AUTO_INCREMENT 번호 공백**: 롤백된 INSERT는 번호만 소비한다. 첫 동기화 시각 근처의 id에 빈 번호가 있는지 본다.
4. **DB 설정과 데드락 기록**
   ```sql
   SHOW VARIABLES LIKE 'innodb_rollback_on_timeout';
   SHOW ENGINE INNODB STATUS;   -- LATEST DETECTED DEADLOCK
   ```

1번에서 데드락이나 락 대기 타임아웃 로그가 나오면 가설이 거의 확정된다. 1번이 깨끗한데 2·3번이 나오면 다른 종류의 부분 롤백을 찾는다.

## 수정 방향

- **트리 재계산 프로시저는 루프가 끝난 뒤 한 번만** 호출한다. 락을 잡는 횟수와 시간이 크게 줄어든다.
- 항목별 catch는 **검증 실패 같은 비즈니스 예외만** 잡는다. `DataAccessException`(데드락, 타임아웃 등)은 다시 던져 전체를 실패시킨다. 트랜잭션이 롤백된 뒤에도 진행을 이어 가면 데이터가 반드시 어긋난다.
- 동기화 요청끼리 동시에 실행되지 않도록 **직렬화**한다(분산 락, 단일 큐 등).
- 데드락은 근본적으로 피할 수 없으므로, 전체 실패 후 **재시도** 정책을 둔다.
- 프로시저 호출 전에는 `EntityManager.flush()`를 호출해 JPA 쓰기 지연 함정도 함께 막는다.

## 덤: 프로시저가 커넥션 세션 상태를 바꾸고 있었다

프로시저 첫머리에 다음 두 줄이 있었다.

```sql
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;
SET AUTOCOMMIT = FALSE;
```

이 설정은 프로시저가 끝난 뒤에도 **풀링된 커넥션에 그대로 남는다.** SQL로 바꾼 설정이라 커넥션 풀은 이를 알지 못하고 원래대로 되돌리지 않는다. 트랜잭션 없이 그 커넥션을 받은 코드는 autocommit이 꺼진 줄 모른 채 쓰기를 하고, 그 쓰기가 커밋되지 않거나 트랜잭션이 열린 채로 남을 수 있다. 트랜잭션 경계는 애플리케이션(Spring)에 맡기고 프로시저에서는 이 두 줄을 빼는 편이 안전하다.

## 정리

| 확인한 것 | 배운 것 |
|---|---|
| 플래그 비트 | 증상이 바뀐 시점의 변경이 원인이라는 보장은 없다. "재실행 효과"를 먼저 의심한다 |
| 커밋 여부 | 같은 트랜잭션에서는 커밋 전 행도 보인다 |
| JPA + MyBatis 혼용 | MyBatis 호출은 Hibernate의 자동 flush 대상이 아니다. 이번 원인은 아니었지만 상시 위험이다 |
| 예외 삼키기 | 데드락은 트랜잭션 전체를 롤백한다. 그 뒤에도 루프를 이어 가면 인메모리 상태와 DB가 어긋난다 |
| 재귀 CTE 갱신 | 루트에서 닿지 않는 행은 에러 없이 빠진다. 갱신 뒤 NULL이 남았는지 검증하는 장치가 필요하다 |
