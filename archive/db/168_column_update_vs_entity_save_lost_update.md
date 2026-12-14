---
title: 한 행의 다른 컬럼을 두 주체가 쓸 때 컬럼 지정 UPDATE 만 써야 하는 이유
type: archive
tags: [archive, lost_update, partial_update, jpa_dirty_checking, concurrency]
draft: true
---

## 질문

수집기와 관리자가 같은 장비 행의 서로 다른 컬럼을 쓰면, 왜 엔티티 저장이 아니라 컬럼을 지정한 UPDATE 만 써야 하는가?

## 답

**엔티티 저장은 "행 전체를 내가 읽은 모습으로 되돌려 쓰는" 동작이라, 그 사이 상대가 바꾼 칸을 옛 값으로 덮기 때문**이다. 이것을 **갱신 손실(lost update)**이라고 한다.

### 무슨 일이 생기나

엔티티 저장(JPA `save`, 일반 ORM 의 `update(entity)`)은 **읽기 → 메모리에서 고치기 → 전체 컬럼을 UPDATE** 순서로 돈다. 기본 설정에서 Hibernate 는 바뀐 칸만이 아니라 **모든 컬럼을 SET** 한다.

```mermaid
sequenceDiagram
  participant C as 수집기
  participant DB as 장비 행
  participant A as 관리자
  C->>DB: SELECT (name_coll=A, name_ovr=null, x=10)
  A->>DB: SELECT (name_coll=A, name_ovr=null, x=10)
  A->>DB: UPDATE … name_ovr='코어1', x=300 (관리자 저장)
  C->>DB: UPDATE name_coll='B', name_ovr=null, x=10 … (수집기 저장, 읽어 둔 값 전체)
  Note over DB: 관리자가 넣은 name_ovr·x 가 사라짐
```

- 수집기는 `name_coll` 하나만 바꿨지만, 메모리에 들고 있던 **옛 `name_ovr`·`x`까지 같이 써 버린다**
- 관리자 쪽도 마찬가지 — 수집기가 그 사이 갱신한 `last_seen` 같은 값을 옛 값으로 되돌린다
- 에러도 안 나고 로그도 안 남는다. 조용히 값이 사라진다

### 컬럼 지정 UPDATE 는 왜 괜찮나

```sql
-- 수집기
UPDATE device SET name_coll = ?, last_seen = NOW() WHERE id = ?
-- 관리자
UPDATE device SET name_ovr = ?, x = ?, y = ? WHERE id = ?
```

- 각자 **자기 칸만** SET 하므로 상대 칸을 건드릴 방법이 없다
- 두 UPDATE 가 동시에 와도 DB 가 행 잠금으로 차례로 실행하고, 둘 다 살아남는다
- 읽고 고치는 단계가 없으니 "읽어 둔 옛 값"이라는 게 애초에 없다

### 다른 해결책과 비교

| 방법 | 어떻게 막나 | 이 상황에 맞나 |
|---|---|---|
| **컬럼 지정 UPDATE** | 자기 칸만 쓴다 | ✅ 가장 단순. 대신 ORM 엔티티 저장을 못 쓰고 SQL 을 직접 쓴다 |
| `@DynamicUpdate`(Hibernate) | 바뀐 칸만 SET 하도록 SQL 생성 | 부분적 — 같은 칸을 둘 다 고치면 여전히 덮음. 읽은 뒤 늦게 저장하는 흐름은 그대로 |
| 낙관적 잠금(`@Version`) | 읽은 뒤 누가 바꿨으면 저장 실패 | ❌ 수집기가 1분마다 쓰면 관리자 저장이 계속 충돌 → 재시도 지옥 |
| 비관적 잠금(`SELECT … FOR UPDATE`) | 읽을 때부터 잠금 | ❌ 사람이 편집하는 동안 잠그면 수집기가 멈춤 |
| **표를 나눔** | 수집기 표 / 관리자 표가 따로 | ✅ 근본 해결 — 같은 행을 같이 쓰는 일 자체가 없어짐 |

### 결국 표 설계 문제

이 규칙이 필요한 건 **쓰는 주체가 다른 값을 한 행에 섞어 둔 탓**이다.

- 수집값(이름·모델·마지막 응답)은 수집기가, 배치(좌표·그룹·숨김)와 보정값은 사람이 쓴다
- 이미 자주 바뀌는 상태·지표는 별도 상태 표로 떼어 둔 경우가 많다 — 같은 이유로 배치도 별도 표(다이어그램 · 레이아웃)로 떼면 엔티티 저장을 써도 안전하다
- "엔티티 저장 금지"는 지키기 어려운 규칙이다. 누군가 편하게 `save(entity)`를 한 줄 쓰는 순간 조용히 깨지고, 테스트에서는 동시에 쓰는 상황이 잘 안 나와 발견도 늦다
