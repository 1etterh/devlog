---
title: 조직 동기화 depth NULL 현장 확인 체크리스트
type: archive
tags: [archive, checklist, debug, stored_procedure, deadlock]
draft: true
---

# 조직 동기화 depth NULL — 현장 확인 체크리스트

> 증상: 동기화는 정상 종료 → 이후 조회에서 **신규 조직의 depth = NULL** 에러
> 대조 실험 결과: DB 초기화 후 같은 조건에서 **플래그 3(BASIC|COUNT)은 NULL, 플래그 1(BASIC)은 정상**
> 모순: 확인한 프로시저 버전에서는 COUNT 블록이 주석이라 1과 3이 같은 경로를 타야 함
> → **"실제로 실행된 것"이 확인한 것과 다른지**부터 본다

---

## 0. 준비물

- [ ] 이 체크리스트 + 필기구
- [ ] 재현용 동기화 요청 데이터 (상위를 찾지 못하는 신규 조직 포함)
- [ ] DB 초기화 방법 확인 (덤프 파일 경로 / 스크립트)
- [ ] 앱 로그 위치 확인 (`syncGroups item failed` 검색용)

---

## 1. 실제 실행된 프로시저 버전 확인 ★최우선

**1-1. 앱이 접속하는 스키마**
- [ ] 테넌트 설정의 JDBC URL 스키마: `________________`

**1-2. 같은 이름의 프로시저가 어느 스키마에 있는지**
```sql
SELECT ROUTINE_SCHEMA, CREATED, LAST_ALTERED
FROM information_schema.ROUTINES
WHERE ROUTINE_NAME = 'SP_UPDATE_GROUP_INFO';
```
- [ ] 결과 스키마 목록: `________________`
- [ ] 1-1의 스키마와 일치하는가?  □ 예  □ 아니오

**1-3. 앱이 접속한 스키마에서 프로시저 원문 확인**
```sql
SHOW CREATE PROCEDURE <앱 스키마>.SP_UPDATE_GROUP_INFO;
```
- [ ] COUNT 블록(`IF _flag & _flag_count > 0`)이 주석인가?  □ 주석  □ **살아 있음**

**1-4. DB 초기화 덤프·스크립트 안의 프로시저**
```bash
grep -n "SP_UPDATE_GROUP_INFO" <덤프파일>
grep -n "_flag_count" <덤프파일>
```
- [ ] 덤프 안의 COUNT 블록:  □ 주석  □ **살아 있음**
- [ ] **초기화 직후** 1-3을 다시 실행했을 때의 COUNT 블록:  □ 주석  □ **살아 있음**

> **COUNT가 살아 있었다면** → "COUNT 실패가 BASIC 결과까지 되돌림"이 유력하다. 4-3과 5-3(COUNT 단독 실행)으로 넘어간다.

---

## 2. 코드 확인

**2-1. 플래그 변경 diff 전체**
- [ ] 바꾼 곳:  □ syncGroups 마지막 호출만  □ insertGroup/updateGroup 내부 호출까지  □ `FLAG_UPDATE_GROUP_COUNT` 상수 값 자체
- [ ] 플래그 외에 함께 바뀐 코드가 있는가?  □ 없음  □ 있음: `________________`

**2-2. ROOT 대체 지정 순서**
- [ ] `upperGroupId = ROOT_GROUP.getSeqId()`가 **insert(save) 전에** 결정되는가?  □ 예  □ 아니오(insert 후 setter/update로 지정)

**2-3. 동기화 호출 방식**
- [ ] 외부 시스템이 동기화를 **여러 덩어리로 동시에** 호출하는가?  □ 예  □ 아니오
- [ ] 서버 인스턴스 수: `____`  /  같은 시간대에 도는 스케줄러:  □ 있음  □ 없음

---

## 3. DB 환경 정보

```sql
SELECT VERSION(), @@sql_mode, @@tx_isolation;
SHOW VARIABLES LIKE 'innodb_rollback_on_timeout';
SHOW VARIABLES LIKE 'max_recursive_iterations';   -- MariaDB
SHOW VARIABLES LIKE 'innodb_lock_wait_timeout';
```
- [ ] VERSION: `____________`
- [ ] sql_mode: `________________________________`
- [ ] tx_isolation: `____________`
- [ ] innodb_rollback_on_timeout:  □ OFF  □ **ON**
- [ ] max_recursive_iterations: `________`
- [ ] innodb_lock_wait_timeout: `____`

---

## 4. 재현 (플래그 3 = BASIC|COUNT)

**4-1. 준비**
- [ ] 플래그를 원래대로(`BASIC | COUNT`) 되돌려 배포
- [ ] DB 초기화
- [ ] 초기화 직후 1-3 재확인 (COUNT 블록 상태:  □ 주석  □ 살아 있음)

**4-2. 동기화 실행 후 즉시 확인 (재동기화 금지)**
```sql
SELECT seq_id, upper_group_id, status, depth, id_path
FROM tb_group WHERE depth IS NULL;
```
- [ ] NULL 행 수: `____`  (시행 횟수 `__`회 중 NULL 발생 `__`회)
- [ ] NULL 행이 신규 조직뿐인가?  □ 예  □ 아니오
- [ ] NULL 행이 신규 조직 **전부**인가, **일부**인가?  □ 전부  □ 일부

**4-3. NULL 행이 어디서 끊기는지 (위로 따라가기)**
```sql
WITH RECURSIVE up AS (
  SELECT seq_id AS start_id, seq_id, upper_group_id, status, 0 AS lvl
  FROM tb_group WHERE depth IS NULL
  UNION ALL
  SELECT u.start_id, g.seq_id, g.upper_group_id, g.status, u.lvl + 1
  FROM up u JOIN tb_group g ON g.seq_id = u.upper_group_id
  WHERE u.lvl < 50
)
SELECT * FROM up ORDER BY start_id, lvl;
```
- [ ] 각 start_id의 마지막 행:
  - □ `upper_group_id = 0`, status A → 루트까지 정상으로 이어짐 (경로 문제 아님)
  - □ `upper_group_id`가 **존재하지 않는 seq_id** → 부모가 사라짐 (데드락 롤백 가설)
  - □ status가 A/S가 아님 → 상태 문제
  - □ `upper_group_id` NULL → 상위가 지정되지 않음

**4-4. 앱 로그**
- [ ] `syncGroups item failed` 발생:  □ 없음  □ 있음 (메시지: `________________`)
- [ ] `Deadlock found` / `Lock wait timeout exceeded`:  □ 없음  □ **있음**
- [ ] 프로시저 관련 SQL 에러 (`SP_UPDATE_GROUP_INFO`, `recursive`, `Truncated` 등):  □ 없음  □ 있음

**4-5. InnoDB 데드락 기록**
```sql
SHOW ENGINE INNODB STATUS;   -- LATEST DETECTED DEADLOCK 섹션
```
- [ ] 동기화 시각의 데드락:  □ 없음  □ **있음**

---

## 5. 재현됐을 때 추가 확인

**5-1. CALL 직전 상태** (`GroupRepositoryImpl.procUpdateGroupInfo` 직전에 MyBatis로 조회해 로그 출력)
```sql
SELECT seq_id, upper_group_id, status FROM tb_group WHERE depth IS NULL;
```
- [ ] 신규 행의 upper_group_id·status가 정상(ROOT 또는 실제 부모, A)인가?  □ 예  □ 아니오

**5-2. 커넥션이 같은지** (같은 위치에서 양쪽 출력)
```java
em.createNativeQuery("SELECT CONNECTION_ID()").getSingleResult();   // JPA
groupUserMapper.selectConnectionId();                               // MyBatis
```
- [ ] JPA `____` / MyBatis `____` → □ 같음  □ **다름**

**5-3. 프로시저 단독 실행** (동기화 직후 상태의 DB에서 직접)
```sql
CALL SP_UPDATE_GROUP_INFO(1);   -- BASIC만
SELECT COUNT(*) FROM tb_group WHERE depth IS NULL;
CALL SP_UPDATE_GROUP_INFO(3);   -- BASIC|COUNT
SHOW WARNINGS;
```
- [ ] CALL(1) 후 NULL 행 수: `____`
- [ ] CALL(3)에서 에러/경고:  □ 없음  □ 있음: `________________`

**5-4. BASIC CTE만 실행**
- 프로시저의 `WITH RECURSIVE cte ... SELECT * FROM cte` 부분만 복사해 실행
- [ ] 결과에 신규 행이 나오는가?  □ 예  □ **아니오**

---

## 6. 과거 흔적 (이미 재동기화로 고쳐진 DB에서도 가능)

**6-1. 부모 id > 자식 id 역전** (위상 정렬 때문에 정상 흐름에서는 생길 수 없음)
```sql
SELECT c.seq_id AS child, c.reg_dt AS child_reg,
       p.seq_id AS parent, p.reg_dt AS parent_reg
FROM tb_group c JOIN tb_group p ON p.seq_id = c.upper_group_id
WHERE p.seq_id > c.seq_id
  AND c.reg_dt BETWEEN '<첫 동기화 시작>' AND '<첫 동기화 종료>';
```
- [ ] 역전 행:  □ 없음  □ 있음 (parent_reg가 재동기화 시각과 일치?  □ 예  □ 아니오)

**6-2. AUTO_INCREMENT 번호 공백** (롤백된 INSERT는 번호만 소비)
```sql
SELECT seq_id, reg_dt FROM tb_group
WHERE reg_dt BETWEEN '<첫 동기화 시작>' AND '<첫 동기화 종료>'
ORDER BY seq_id;
```
- [ ] 연속되지 않은 번호:  □ 없음  □ 있음 (`________`)

---

## 7. 대조 실험 (플래그 1 = BASIC)

- [ ] DB 초기화 → 플래그 1로 배포 → 같은 데이터로 동기화
- [ ] 시행 `__`회 중 NULL 발생 `__`회
- [ ] 4번과 결과가 결정적으로 다른가? (3은 매번 NULL, 1은 매번 정상)  □ 예  □ 아니오

---

## 8. 판정표

| 확인 결과 | 결론 | 다음 할 일 |
|---|---|---|
| 1번에서 실행된 프로시저의 COUNT가 **살아 있음** | COUNT 실패가 BASIC을 되돌림 | 5-3 에러 메시지로 COUNT 실패 원인 확인 (순환 데이터, CTE 정의 순서 호환성 등) |
| 1번 정상 + 2-1에서 플래그 외 변경 발견 | 함께 바뀐 코드가 원인 | 그 변경만 따로 되돌려 재현 |
| 4-3에서 존재하지 않는 부모 + 4-4/4-5에서 데드락 | 데드락 롤백 후 예외를 삼켜 맵과 DB가 어긋남 | 프로시저는 마지막 1회만 호출, DB 예외는 다시 던짐, 동기화 직렬화 |
| 5-1에서 upper/status 비정상 | JPA 미flush | 프로시저 호출 전 `em.flush()` |
| 5-2에서 커넥션 다름 | 트랜잭션 연결 설정 문제 | 트랜잭션 매니저와 MyBatis DataSource 설정 점검 |
| 7번에서 결정적 차이 없음 | 플래그는 무관, 확률적 문제 | 4-4/4-5 데드락 쪽으로 집중 |

---

## 9. 수정 검증

- [ ] 판정에 맞는 수정 적용 후 배포
- [ ] DB 초기화 → 플래그 3(원래 값)으로 동기화 `__`회
- [ ] 매번 `SELECT COUNT(*) FROM tb_group WHERE depth IS NULL;` = **0**
- [ ] 이후 조회 화면 에러 없음

---

## 메모

```
____________________________________________________________

____________________________________________________________

____________________________________________________________

____________________________________________________________
```
