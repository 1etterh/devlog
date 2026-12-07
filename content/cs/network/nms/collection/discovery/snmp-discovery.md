---
title: "SNMP로 네트워크 구성 파악하기 (예시)"
type: reference
tags:
  - reference
  - network
  - nms
  - RFC
  - IEEE
  - 참고
draft: false
---

장비 4대짜리 망을 예로, NMS가 **시드 1대**에서 출발해 [[cs/network/nms/collection/snmp|SNMP]]로 장비 정보와 LLDP 이웃 테이블을 읽어 가며 [[cs/network/nms/data/topology/node|노드]] · [[cs/network/nms/data/topology/interface|인터페이스]] · [[cs/network/nms/data/topology/link|링크]]를 채우는 과정을 따라간다. 이웃 테이블이 장비 안에서 어떻게 만들어지고 무엇을 담는지는 [[cs/network/nms/collection/discovery/lldp-discovery|LLDP로 이웃 알아내기]]. 수집 방법 전체에서의 위치는 [[cs/network/nms/collection/index#수집-방법-목록|수집 › 수집 방법 목록]]의 1번(SNMP 폴링) · 4번(LLDP 이웃 조회).

## 하는 일별로 보면

"노드 추가는 LLDP, 상태 추적은 SNMP"로 나뉘지 않는다. NMS는 어느 경우든 **SNMP로만** 장비와 대화하고, 달라지는 것은 읽는 MIB다.

| 하는 일       | NMS가 쓰는 프로토콜                    | 읽는 것                                        | LLDP의 역할            |
| ---------- | ------------------------------- | ------------------------------------------- | ------------------- |
| 이웃 · 링크 발견 | SNMP                            | LLDP-MIB (`lldpRemTable`)                   | 장비 안에 이웃 테이블을 만들어 둠 |
| 노드 등록      | SNMP                            | SNMPv2-MIB (`sysName` 등), IF-MIB (인터페이스 목록) | 없음                  |
| 상태 추적      | SNMP 폴링 · trap, [[cs/network/nms/collection/ping\|ping]] | IF-MIB (`ifOperStatus`, 카운터) 등              | 없음                  |
| 링크 변화 추적   | SNMP                            | LLDP-MIB를 주기적으로 다시 읽음                       | 이웃 테이블을 계속 갱신       |

- LLDP는 노드 **후보**(이름 · 섀시 ID · 관리 IP)만 알려 준다. 등록은 그 IP가 SNMP에 응답해야 된다.
- LLDP의 주된 산출물은 노드가 아니라 **링크**다. 등록 후에도 주기적으로 다시 읽어야 케이블 변경이 반영된다.

## 예시 망

실제 배선은 아래와 같다. NMS는 이 그림을 **모르는 상태**에서 시작하고, 아는 것은 시드 `10.0.0.1`과 SNMP 접속 정보뿐이다.

```mermaid
flowchart TD
    C["core-01<br/>10.0.0.1"]
    D1["dist-01<br/>10.0.0.11"]
    D2["dist-02<br/>10.0.0.12"]
    A["acc-01<br/>10.0.0.21<br/>(SNMP 응답 없음)"]
    S["srv-01<br/>(LLDP 꺼짐)"]

    C -- "Gi1/0/1 ↔ Gi1/0/24" --- D1
    C -- "Gi1/0/2 ↔ Gi1/0/24" --- D2
    D1 -- "Gi1/0/1 ↔ Gi0/1" --- A
    D2 -- "Gi1/0/1 ↔ Gi0/2" --- A
    A -- "Gi0/10 ↔ eth0" --- S
```

| 장비 | 관리 IP | LLDP | SNMP | 비고 |
|---|---|---|---|---|
| core-01 | 10.0.0.1 | 켜짐 | 응답 | 시드 |
| dist-01 | 10.0.0.11 | 켜짐 | 응답 | |
| dist-02 | 10.0.0.12 | 켜짐 | 응답 | |
| acc-01 | 10.0.0.21 | 켜짐 | **응답 없음** | community 불일치 · ACL 차단 등 |
| srv-01 | — | **꺼짐** | — | |

## 읽는 테이블

LLDP-MIB는 표준 mib-2(`1.3.6.1.2.1`)가 아니라 IEEE 가지 `1.0.8802.1.1.2` 아래에 있다 ([[standards/001_oid|OID]]).

| 테이블 · 항목 | OID | 가져오는 것 | 출처 |
|---|---|---|---|
| `sysName` · `sysDescr` · `sysObjectID` | `1.3.6.1.2.1.1` | 장비 이름 · 설명 · 제조사 모델 | SNMPv2-MIB (RFC 3418) |
| `ifTable` · `ifXTable` | `1.3.6.1.2.1.2.2` · `1.3.6.1.2.1.31.1.1` | 인터페이스 목록 (`ifIndex`, `ifName`, `ifOperStatus`, `ifHighSpeed`) | IF-MIB (RFC 2863) |
| `lldpLocChassisId` · `lldpLocSysName` | `1.0.8802.1.1.2.1.3.2` · `…3.3` | **내** 장비 식별자(보통 MAC) · 이름 | LLDP-MIB (IEEE 802.1AB) |
| `lldpLocPortTable` | `1.0.8802.1.1.2.1.3.7` | **내** 포트 (`lldpLocPortNum` → `lldpLocPortId` · `lldpLocPortDesc`) | LLDP-MIB |
| `lldpRemTable` | `1.0.8802.1.1.2.1.4.1` | **이웃** (`lldpRemChassisId`, `lldpRemPortId`, `lldpRemPortDesc`, `lldpRemSysName`, `lldpRemSysCapEnabled`) | LLDP-MIB |
| `lldpRemManAddrTable` | `1.0.8802.1.1.2.1.4.2` | 이웃의 **관리 IP** → 다음에 물어볼 주소 | LLDP-MIB |

`lldpRemTable`의 인덱스는 `lldpRemTimeMark . lldpRemLocalPortNum . lldpRemIndex` 세 개다. 가운데 값이 "내 어느 포트에서 들었나"이고, 이것으로 내 포트 테이블과 잇는다.

```mermaid
flowchart LR
    subgraph L["core-01 (물어본 장비)"]
        REM["lldpRemTable<br/>인덱스: timeMark . <b>localPortNum</b> . remIndex"]
        LOC["lldpLocPortTable<br/>lldpLocPortNum → lldpLocPortId"]
        IF["ifXTable<br/>ifIndex → ifName"]
        MAN["lldpRemManAddrTable<br/>이웃 관리 IP"]
    end
    REM -- "localPortNum" --> LOC
    LOC -- "이름 · ifIndex로 맞춤" --> IF
    REM -- "같은 인덱스" --> MAN
    REM -- "lldpRemChassisId · lldpRemPortId" --> R["이웃 장비 · 포트"]
    MAN -- "IP" --> NEXT["다음 SNMP 조회 대상"]
```

- `lldpRemLocalPortNum`이 `ifIndex`와 같은 장비가 많지만 **보장되지 않는다.** `lldpLocPortTable`을 거쳐 포트 이름으로 맞추는 쪽이 안전하다.
- `lldpRemPortId`의 형식은 `lldpRemPortIdSubtype`에 따라 다르다(인터페이스 이름 · MAC · 로컬 번호 등). 이름이 아니면 `lldpRemPortDesc`를 같이 본다.

## 조회 예시

시드 core-01에 묻는다 (v2c, 출력은 줄임).

```
$ snmpwalk -v2c -c public 10.0.0.1 LLDP-MIB::lldpRemSysName
LLDP-MIB::lldpRemSysName.0.1.1 = STRING: dist-01
LLDP-MIB::lldpRemSysName.0.2.1 = STRING: dist-02

$ snmpwalk -v2c -c public 10.0.0.1 LLDP-MIB::lldpRemPortId
LLDP-MIB::lldpRemPortId.0.1.1 = STRING: Gi1/0/24
LLDP-MIB::lldpRemPortId.0.2.1 = STRING: Gi1/0/24

$ snmpwalk -v2c -c public 10.0.0.1 LLDP-MIB::lldpLocPortId
LLDP-MIB::lldpLocPortId.1 = STRING: Gi1/0/1
LLDP-MIB::lldpLocPortId.2 = STRING: Gi1/0/2
```

`lldpRemSysName.0.1.1`의 가운데 `1`이 `lldpRemLocalPortNum`이다 → `lldpLocPortId.1` = `Gi1/0/1`. 따라서 "core-01 `Gi1/0/1` 건너편은 dist-01 `Gi1/0/24`"가 된다.

같은 방식으로 네 장비에서 읽힌 결과를 모으면 이렇다.

| 물어본 장비 | 내 포트 | 이웃 장비 | 이웃 포트 | 이웃 관리 IP |
|---|---|---|---|---|
| core-01 | Gi1/0/1 | dist-01 | Gi1/0/24 | 10.0.0.11 |
| core-01 | Gi1/0/2 | dist-02 | Gi1/0/24 | 10.0.0.12 |
| dist-01 | Gi1/0/24 | core-01 | Gi1/0/1 | 10.0.0.1 |
| dist-01 | Gi1/0/1 | acc-01 | Gi0/1 | 10.0.0.21 |
| dist-02 | Gi1/0/24 | core-01 | Gi1/0/2 | 10.0.0.1 |
| dist-02 | Gi1/0/1 | acc-01 | Gi0/2 | 10.0.0.21 |
| acc-01 | — | (SNMP 응답 없음) | — | — |

## 발견 흐름

시드에서 시작하는 너비 우선 탐색이다. 대기열에 IP를 넣고, 꺼내서 묻고, 새 이웃의 관리 IP를 다시 넣는다.

```mermaid
flowchart TD
    S["시드 IP를 대기열에 넣음"] --> Q{"대기열이<br/>비었나"}
    Q -- "예" --> M["이웃 기록을 링크로 합침"]
    Q -- "아니오" --> P["IP 하나 꺼냄"]
    P --> R{"IP 대역 · 깊이<br/>범위 안인가"}
    R -- "아니오" --> Q
    R -- "예" --> G["SNMP GET system<br/>(인증 정보를 차례로 시도)"]
    G --> OK{"응답?"}
    OK -- "없음" --> U["미확인 노드로 남김<br/>(이웃 기록에 나온 이름 · 포트만)"]
    U --> Q
    OK -- "있음" --> D{"이미 본 장비인가<br/>(lldpLocChassisId)"}
    D -- "예" --> Q
    D -- "아니오" --> W["노드 등록<br/>WALK ifXTable → 인터페이스<br/>WALK lldpLocPortTable · lldpRemTable"]
    W --> N["WALK lldpRemManAddrTable<br/>→ 이웃 관리 IP를 대기열에"]
    N --> Q
```

예시 망에서는 이렇게 진행된다.

| 단계 | 꺼낸 IP | 결과 | 대기열에 추가 |
|---|---|---|---|
| 1 | 10.0.0.1 (시드) | core-01 등록, 이웃 2건 | 10.0.0.11, 10.0.0.12 |
| 2 | 10.0.0.11 | dist-01 등록, 이웃 2건 | 10.0.0.21 (10.0.0.1은 이미 봄) |
| 3 | 10.0.0.12 | dist-02 등록, 이웃 2건 | — (둘 다 이미 대기열 · 방문) |
| 4 | 10.0.0.21 | 응답 없음 → acc-01은 **미확인 노드** | — |

- "이미 본 장비"는 IP가 아니라 **섀시 ID**로 가린다. 장비 하나가 IP를 여러 개 가질 수 있어서 IP로만 보면 같은 장비가 두 번 등록된다 ([[cs/network/nms/data/topology/node#수집-방법|노드 › 수집 방법]]).
- IP 대역 · 깊이 · 인증 정보 목록은 발견 작업 설정이다 ([[cs/network/nms/collection/index#시드와의-관계|수집 › 시드와의 관계]]).

### 헷갈리기 쉬운 점

"시드의 `lldpRemTable`을 읽어 이웃 IP를 대기열에 넣고 반복한다"는 큰 흐름은 맞지만 네 군데가 다르다.

| 생각하기 쉬운 것 | 실제 |
|---|---|
| `lldpRemTable`에서 이웃 IP를 확인 | IP는 `lldpRemTable`이 아니라 **`lldpRemManAddrTable`** 에 있다. 같은 인덱스로 이어진다 |
| 대기열에 계속 추가 | **이미 본 장비는 건너뛰어야** 한다. A가 B를, B가 다시 A를 알리므로 그냥 넣으면 끝나지 않는다 |
| `lldpRemTable`만 모음 | 장비마다 **장비 정보 · 인터페이스 목록도 같이** 읽어야 노드가 등록된다 |
| 이웃 IP는 항상 나온다 | 관리 주소는 **선택 항목**이라 안 알리는 장비가 있다. 그러면 그 이웃은 대기열에 못 넣는다 |

### 장비 하나에서 읽는 것

| 읽는 것 | 용도 |
|---|---|
| SNMPv2-MIB `sysName` 등, `lldpLocChassisId` | 노드 등록, 이미 본 장비인지 판별 |
| IF-MIB `ifXTable` | 인터페이스 목록 |
| `lldpLocPortTable` | 내 포트 번호 → 이름 |
| `lldpRemTable` | 이웃 장비 · 포트 (링크의 근거) |
| `lldpRemManAddrTable` | 이웃 관리 IP (다음에 물어볼 주소) |

### 이웃 IP가 안 나올 때

| 방법 | 내용 |
|---|---|
| IP 대역 스캔 | 대역을 [[cs/network/nms/collection/ping\|ping]] · SNMP로 훑어 찾은 뒤 섀시 ID로 이웃 기록과 맞춤 |
| ARP 테이블 | 이웃의 MAC(섀시 ID가 MAC일 때)으로 IP를 찾음 (IP-MIB `ipNetToPhysicalTable`) |
| 수동 등록 | 사람이 IP를 넣음 |

- 관리 IP가 무엇이고 LLDP가 알린 주소가 왜 안 닿을 수 있는지는 [[cs/network/nms/collection/discovery/management-ip|관리 IP]].

## 링크로 합치기

케이블 하나는 양쪽 장비가 각각 알리므로 이웃 기록이 **2건** 나온다. 양 끝 `(장비, 포트)` 쌍을 순서 없이 비교해 같은 것을 하나로 합친다.

```mermaid
flowchart LR
    R1["core-01 Gi1/0/1 → dist-01 Gi1/0/24"] --> K1["키: {core-01:Gi1/0/1, dist-01:Gi1/0/24}"]
    R2["dist-01 Gi1/0/24 → core-01 Gi1/0/1"] --> K1
    K1 --> L1["링크 1개 · 양쪽 확인"]

    R3["dist-01 Gi1/0/1 → acc-01 Gi0/1"] --> K2["키: {dist-01:Gi1/0/1, acc-01:Gi0/1}"]
    K2 --> L2["링크 1개 · 한쪽만 확인"]
```

| 링크 | 끝점 A | 끝점 B | 근거 |
|---|---|---|---|
| 1 | core-01 Gi1/0/1 | dist-01 Gi1/0/24 | 양쪽 확인 |
| 2 | core-01 Gi1/0/2 | dist-02 Gi1/0/24 | 양쪽 확인 |
| 3 | dist-01 Gi1/0/1 | acc-01 Gi0/1 | 한쪽만 확인 (dist-01) |
| 4 | dist-02 Gi1/0/1 | acc-01 Gi0/2 | 한쪽만 확인 (dist-02) |

- 장비는 이름(`lldpRemSysName`)이 아니라 `lldpRemChassisId`로 맞춘다. 이름은 중복 · 미설정일 수 있다.
- "한쪽만 확인"은 링크가 단방향이라는 뜻이 아니라 **근거가 한쪽에만** 있다는 뜻이다 ([[cs/network/nms/data/topology/link#방향|링크 › 방향]]).

## 결과

NMS가 그린 구성. 실제 배선과 비교하면 acc-01은 **이름 · 포트만 아는 노드**로 남고, srv-01은 **아예 없다**.

```mermaid
flowchart TD
    C["core-01"]
    D1["dist-01"]
    D2["dist-02"]
    A["acc-01<br/>(미확인: 이웃 기록으로만 앎)"]

    C == "Gi1/0/1 ↔ Gi1/0/24" === D1
    C == "Gi1/0/2 ↔ Gi1/0/24" === D2
    D1 -. "Gi1/0/1 ↔ Gi0/1 (한쪽만)" .- A
    D2 -. "Gi1/0/1 ↔ Gi0/2 (한쪽만)" .- A

    classDef unknown stroke-dasharray: 5 5
    class A unknown
```

| 대상 | 실제 | NMS가 파악한 것 | 이유 |
|---|---|---|---|
| core-01 · dist-01 · dist-02 | 있음 | 노드 · 인터페이스 · 링크 전부 | SNMP · LLDP 모두 됨 |
| acc-01 | 있음 | 이름 · 섀시 ID · 연결된 포트 2개만 | LLDP는 알렸지만 SNMP로 못 읽음 → 인터페이스 목록 없음 |
| acc-01 ↔ srv-01 링크 | 있음 | 없음 | acc-01의 이웃 테이블을 못 읽음. 읽었어도 srv-01이 LLDP를 안 보냄 |
| srv-01 | 있음 | 없음 | LLDP 꺼짐 |

## 한계와 보완

| 안 보이는 경우 | 보완 방법 | 출처 |
|---|---|---|
| 장비가 SNMP에 응답 안 함 | 접속 정보 · ACL 확인. 그동안은 미확인 노드로 표시 | — |
| 상대가 LLDP를 안 보냄 (서버, 비관리 스위치, 무선 AP 일부) | 스위치 MAC 주소 테이블 + ARP 테이블로 "어느 포트에 누가 붙었나" 추정 | Q-BRIDGE-MIB `dot1qTpFdbTable` (RFC 4363), IP-MIB `ipNetToPhysicalTable` (RFC 4293) |
| 시스코 구간에서 LLDP 대신 CDP만 켜짐 | CDP 이웃 테이블 조회 | 참고: CISCO-CDP-MIB (제조사 MIB) |
| [[cs/network/nms/collection/discovery/lag\|LAG]](포트 묶음) | LLDP는 **물리 포트마다** 이웃을 알린다. 묶음 관계는 따로 읽어 합친다 | IEEE 802.1AX LAG MIB `dot3adAggPortTable`, IF-MIB `ifStackTable` |
| 3계층 이웃 (라우팅 경로, 터널) | LLDP는 2계층 인접만 안다. 라우팅 테이블 · OSPF/BGP 이웃은 별도 MIB | IP-FORWARD-MIB (RFC 4292), OSPF-MIB (RFC 4750) |
| 이웃 정보가 오래됨 | TTL(기본 120초)이 지나면 장비가 지우므로, 폴링 시점에 없으면 링크 끊김 후보 | IEEE 802.1AB |

- 추정으로 만든 링크는 틀릴 수 있으므로 LLDP 근거 링크와 **구분해서** 저장한다 ([[cs/network/nms/collection/index#방법별-비교|수집 › 방법별 비교]]의 6번).
