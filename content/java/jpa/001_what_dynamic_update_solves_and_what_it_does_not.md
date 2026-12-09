---
title: "@DynamicUpdate는 동시 수정 문제를 어디까지 막아 주는가"
type: question
tags: [question, jpa, hibernate, dynamic_update, dirty_checking, lost_update, optimistic_locking, conditional_update]
draft: true
---

## 의문

한 테이블의 같은 행을 두 주체가 함께 고친다. 스케줄러(수집기)는 상태 · 지표 컬럼을 고치고, 관리자 화면은 이름 · 위치 컬럼을 고친다. 이런 구조에서 "서로 남의 컬럼을 덮어쓰지 않도록 컬럼을 지정한 SQL만 쓴다, 그래서 JPA 대신 SQL을 쓴다"는 설계 결정을 봤다.

그런데 Hibernate의 `@DynamicUpdate`를 붙이면 바뀐 컬럼만 UPDATE하지 않나? 그렇다면 JPA로도 충분한 것 아닌가?

## 답

**다른 컬럼끼리의 덮어쓰기는 `@DynamicUpdate`로 막힌다.** "자기 컬럼만 고친다"는 목적 하나만으로는 JPA를 버릴 이유가 되지 않는다.

막히지 않는 것은 **읽은 값을 보고 판단한 뒤 쓰는 갱신**이다. 예를 들어 "비어 있을 때만 채운다"가 그렇다. 이건 덮어쓰는 컬럼의 범위 문제가 아니라, 읽기와 쓰기 사이에 값이 바뀌는 경쟁 문제다.

### @DynamicUpdate가 없을 때 생기는 일

Hibernate는 기본적으로 엔티티의 **모든 컬럼**을 SET에 넣은 UPDATE를 미리 만들어 두고 쓴다. 그래서 바꾸지 않은 컬럼도 "내가 읽었던 옛 값"으로 다시 쓴다.

```mermaid
sequenceDiagram
    participant A as 수집기 (트랜잭션 A)
    participant DB
    participant B as 관리자 (트랜잭션 B)
    A->>DB: SELECT (name='sw1', status='UP')
    B->>DB: UPDATE SET name='core-sw1'
    A->>A: status = 'DOWN' 로 변경
    A->>DB: UPDATE SET name='sw1', status='DOWN'
    Note over DB: 관리자가 바꾼 이름이 옛 값으로 되돌아감
```

`@DynamicUpdate`를 붙이면 flush 때 dirty checking으로 바뀐 필드만 골라 `UPDATE ... SET status='DOWN'`만 보낸다. 관리자가 바꾼 `name`은 건드리지 않는다.

### @DynamicUpdate로도 남는 경쟁

"좌표가 비어 있으면 다른 행의 좌표를 옮겨 온다" 같은 조건부 갱신을 엔티티로 하면 이렇게 된다.

```mermaid
sequenceDiagram
    participant A as 수집기 (병합)
    participant DB
    participant B as 관리자
    A->>DB: SELECT (pos_x = NULL)
    B->>DB: UPDATE SET pos_x = 120
    A->>A: NULL 이니까 pos_x = 40 으로 채움
    A->>DB: UPDATE SET pos_x = 40
    Note over DB: 관리자가 놓은 좌표를 덮어씀
```

`pos_x`는 A가 실제로 바꾼 필드라서 `@DynamicUpdate`도 SET에 넣는다. 판단 근거(NULL)가 이미 낡았다는 사실은 dirty checking이 알 수 없다.

`@OptimisticLocking(type = DIRTY)`를 더하면 이 경우는 잡힌다. WHERE에 `pos_x IS NULL`(읽었던 옛 값)이 붙어서 0행 갱신 → 예외가 난다. 대신 재시도 로직을 따로 짜야 한다.

컬럼 지정 SQL은 판단과 쓰기를 한 문장에 넣어서 DB가 원자적으로 처리하게 한다.

```sql
UPDATE device
   SET pos_x = IF(pos_x IS NULL, :x, pos_x)
 WHERE id = :id;
```

이건 JPA로도 할 수 있다. JPQL bulk update(`@Modifying @Query("UPDATE Device d SET d.posX = :x WHERE d.id = :id AND d.posX IS NULL")`)를 쓰면 된다. 다만 영속성 컨텍스트를 거치지 않아서, 이미 로딩된 엔티티는 낡은 값을 들고 있게 된다. 결국 경쟁이 있는 갱신은 "엔티티를 고쳐 flush"가 아니라 "조건을 넣은 UPDATE 한 문장"으로 써야 한다는 점은 JPA든 아니든 같다.

## 동시 수정 대응 방법 정리

| 방법 | 막는 것 | 못 막는 것 · 주의 |
|---|---|---|
| 기본 (전체 컬럼 UPDATE) | 없음 | 다른 컬럼도 옛 값으로 덮어씀 |
| `@DynamicUpdate` | 다른 컬럼끼리의 덮어쓰기 | 같은 컬럼은 나중에 쓴 쪽이 이김, 조건부 갱신 경쟁 |
| `@Version` (낙관적 잠금, 행 단위) | 읽은 뒤 행이 바뀌었으면 예외 | 다른 컬럼을 고쳐도 충돌로 봄. 수집기처럼 자주 쓰는 쪽이 있으면 예외가 잦음 |
| `@OptimisticLocking(type = DIRTY)` + `@DynamicUpdate` | 내가 바꾼 컬럼이 읽은 뒤 바뀌었으면 실패 (WHERE에 옛 값 비교) | 버전 컬럼 없이 동작. 판단에 쓴 컬럼이 SET에 없으면 그 컬럼의 변경은 못 잡음 |
| 비관적 잠금 (`SELECT ... FOR UPDATE`) | 읽기부터 쓰기까지 다른 쓰기를 막음 | 잠금 대기. 대량 갱신 주기와 화면 저장이 서로 기다림 |
| 조건을 넣은 UPDATE 한 문장 (SQL · JPQL bulk) | 판단과 쓰기를 원자적으로 처리 | 영속성 컨텍스트와 어긋날 수 있음 (bulk 뒤 clear 필요) |

## 성능 쪽 차이

수집기가 주기마다 수백 행을 고치는 경우에는 이런 차이도 있다.

- **엔티티 방식**: 행마다 SELECT로 로딩한 뒤 UPDATE한다. 컬럼 지정 SQL은 UPDATE만 보낸다.
- **문장 재사용**: `@DynamicUpdate`는 바뀐 컬럼 조합마다 SQL 문자열이 달라진다. 미리 만들어 둔 문장을 못 쓰고, JDBC 배치도 같은 문장끼리만 묶여서 효율이 떨어진다.

## 결론

- "남의 컬럼을 덮어쓰지 않기"만이 목적이면 `@DynamicUpdate`로 충분하다.
- SQL을 직접 쓰는 진짜 이점은 **조건부 갱신을 한 문장으로 원자적으로 처리**하는 것과 대량 갱신 비용이다. 그리고 이건 JPA 안에서도 JPQL bulk update로 얻을 수 있다.
- 이런 조건부 갱신이 필요해지는 근본 원인은, 성격이 다른 데이터(수집값 · 사람이 정한 배치)가 한 행에 같이 있다는 데 있는 경우가 많다. 쓰는 주체가 다른 데이터를 다른 테이블로 나누면, 경쟁 자체가 사라지기도 한다.
