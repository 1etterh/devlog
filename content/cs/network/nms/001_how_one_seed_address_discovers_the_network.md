---
title: 시드 주소 하나로 NMS는 망 전체를 어떻게 알아내는가
type: question
tags: [question, nms, lldp, snmp, topology_discovery, lldp_mib, network]
draft: false
---

## 의문

NMS에 장비 IP 하나(시드)와 SNMP 접속 정보만 주면 망 전체 구성도가 그려진다. 이 과정을 처음에는 이렇게 이해했다.

> 노드를 찾아 추가하는 것은 LLDP, 등록된 노드의 상태를 추적하는 것은 SNMP다. 시드의 `lldpRemTable`에서 이웃 IP를 읽어 대기열에 넣고, 대기열을 돌며 반복한다.

큰 흐름은 맞았지만 꼬리 질문을 이어 가며 네 군데가 고쳐졌다.

1. LLDP와 SNMP는 정말 **"추가 / 상태 추적"으로 나뉘는가?**
2. 이웃을 대기열에 넣어 가며 탐색하는 흐름은 **어디가 빠져 있는가?**
3. 이웃 장비와 그 장비의 관리 IP는 **무엇으로 이어지는가?**
4. 두 장비 사이에 케이블이 여러 가닥이면 **어느 포트끼리 연결됐는지 어떻게 아는가?**

## 정정 1 — 단계가 아니라 대화 상대가 다르다

NMS는 LLDP로 대화하지 않는다. LLDP는 케이블로 직접 붙은 장비끼리 주고받고, NMS가 장비에 보내는 것은 언제나 SNMP다.

| | LLDP | SNMP |
|---|---|---|
| 누구와 누구 사이 | 직접 붙은 장비끼리 | NMS ↔ 장비 |
| 하는 일 | 자기 정보를 주기적으로 알리고, 받은 것을 이웃 테이블에 저장 | 장비 안의 값을 읽음 |
| 범위 | 바로 옆 장비까지만 | IP로 닿는 모든 장비 |
| 출처 | IEEE 802.1AB | RFC 3411 ~ 3418 |

```mermaid
sequenceDiagram
    participant N as NMS
    participant A as 스위치 A
    participant B as 스위치 B

    Note over A,B: LLDP — 장비끼리, 주기적으로
    A->>B: 나는 A, 포트 1
    B->>A: 나는 B, 포트 24
    Note over A: 이웃 테이블에 B 저장

    Note over N,A: SNMP — NMS가 물으러 감
    N->>A: 이웃 테이블 읽기 (LLDP-MIB)
    A-->>N: 포트 1 건너편 = B 포트 24
```

LLDP가 이웃 정보를 장비 안에 쌓고, SNMP가 그것을 NMS로 꺼내 온다. "LLDP로 발견한다"는 말은 정확히는 "SNMP로 LLDP-MIB를 읽어 발견한다"다. 그리고 LLDP는 노드를 추가하지 않는다. 이웃 기록은 후보일 뿐이고, 그 관리 IP가 SNMP에 응답해야 노드로 등록된다.

## 정정 2 — 탐색 흐름에서 빠져 있던 네 가지

| 생각한 것 | 정정 |
|---|---|
| `lldpRemTable`에서 이웃 IP를 읽는다 | IP는 `lldpRemManAddrTable`에 있다 |
| 이웃을 대기열에 계속 넣는다 | 이미 본 장비는 건너뛴다. A가 B를, B가 다시 A를 알리므로 그냥 넣으면 끝나지 않는다 |
| 이웃 테이블만 모은다 | 장비마다 장비 정보 · 인터페이스 목록도 읽어야 노드가 등록된다 |
| 이웃 IP는 항상 나온다 | 관리 주소는 선택 항목이라 안 알리는 장비가 있다 |

```mermaid
flowchart TD
    S["시드 IP를 대기열에"] --> P["대기열에서 IP 하나 꺼냄"]
    P --> G["SNMP: 장비 정보 · 섀시 ID 읽기"]
    G --> V{"응답 있고<br/>처음 보는 섀시 ID?"}
    V -- "아니오" --> E{"대기열 비었나"}
    V -- "예" --> R["노드 등록<br/>SNMP: 인터페이스 목록"]
    R --> L["SNMP: lldpRemTable<br/>(이웃 장비 · 포트)"]
    L --> M["SNMP: lldpRemManAddrTable<br/>(이웃 관리 IP)"]
    M --> Q["범위 안의 IP를 대기열에 추가"]
    Q --> E
    E -- "아니오" --> P
    E -- "예" --> D["모은 이웃 기록을 링크로 합침"]
```

"이미 봤나"는 IP가 아니라 **섀시 ID**로 가린다. 장비 하나가 IP를 여러 개 가져서 IP로만 보면 같은 장비를 두 번 등록한다. IP 대역이나 깊이 제한을 두지 않으면 관리 범위 밖의 장비까지 따라간다.

## 정정 3 — 이웃과 관리 IP는 인덱스 앞 세 칸으로 잇는다

섀시 ID로 잇는 것이 아니다. `lldpRemManAddrTable`에는 섀시 ID 열이 없고, `lldpRemTable`의 인덱스를 그대로 가져와 뒤에 주소를 덧붙인 구조다.

| 테이블 | 인덱스 |
|---|---|
| `lldpRemTable` | timeMark . **내 포트 번호** . remIndex |
| `lldpRemManAddrTable` | timeMark . **내 포트 번호** . remIndex . 주소 종류 . 주소 |

```
LLDP-MIB::lldpRemSysName.0.1.1                        = STRING: dist-01
LLDP-MIB::lldpRemManAddrIfSubtype.0.1.1.1.4.10.0.0.11 = INTEGER: ifIndex(2)
```

앞의 `0.1.1`이 같으므로 "dist-01의 관리 IP는 10.0.0.11"이 된다. 주소는 조회 결과의 값 칸이 아니라 **OID 뒤쪽**에 들어 있다는 점이 함정이다. `remIndex`는 장비가 붙인 임의 번호라 이웃을 새로 배우면 바뀌므로, 두 테이블은 같은 폴링 주기에 읽어서 맞춘다.

## 정정 4 — 포트 짝은 "받은 자리"로 정해진다

광고에는 상대 장비와 상대 포트만 실려 온다. 그런데도 내 쪽 포트를 아는 이유는, 광고가 포트마다 따로 나가고 받은 쪽이 **어느 포트로 받았는지**를 인덱스로 삼아 저장하기 때문이다.

| 내 포트 (인덱스에서) | 상대 장비 | 상대 포트 | 결론 |
|---|---|---|---|
| 1 | B | Gi1/0/5 | A 포트 1 ↔ B Gi1/0/5 |
| 2 | B | Gi1/0/6 | A 포트 2 ↔ B Gi1/0/6 |

케이블이 두 가닥이면 이웃 기록도 두 줄이 된다. 한쪽 장비의 이웃 테이블만 읽어도 양 끝 포트 짝이 나오고, 양쪽을 다 읽는 이유는 짝을 알아내기 위해서가 아니라 **교차 확인**을 위해서다. 한쪽 기록만 있으면 "한쪽만 확인"으로 둔다.

## 장비 하나에서 읽는 것

| 읽는 것 | 용도 |
|---|---|
| SNMPv2-MIB `sysName` 등, `lldpLocChassisId` | 노드 등록, 이미 본 장비인지 판별 |
| IF-MIB `ifXTable` | 인터페이스 목록 |
| `lldpLocPortTable` | 내 포트 번호 → 이름 |
| `lldpRemTable` | 이웃 장비 · 포트 (링크의 근거) |
| `lldpRemManAddrTable` | 이웃 관리 IP (다음에 물어볼 주소) |

## 결론

- LLDP와 SNMP는 단계가 아니라 대화 상대로 나뉜다. 장비끼리 LLDP로 이웃 테이블을 쌓고, NMS는 SNMP로 그 테이블을 읽는다.
- 탐색은 "대기열에서 IP를 꺼내 읽고, 처음 보는 섀시 ID면 등록하고, 이웃의 관리 IP를 대기열에 넣는" 반복이다. 이웃 기록은 후보이고 SNMP 응답이 있어야 노드가 된다.
- 이웃과 관리 IP는 두 테이블의 인덱스 앞 세 칸으로 잇고, 포트 짝은 광고를 받은 포트 번호로 정해진다.
- 이웃 테이블은 그 시점의 스냅샷이다. 케이블 변경을 따라가려면 발견 뒤에도 주기적으로 다시 읽는다.

예시 망으로 한 단계씩 따라간 과정은 [[cs/network/nms/collection/discovery/snmp-discovery|SNMP로 네트워크 구성 파악하기]], 이웃 테이블의 내용은 [[cs/network/nms/collection/discovery/lldp-discovery|LLDP로 이웃 알아내기]], 관련 개념은 [[cs/network/nms/collection/discovery/management-ip|관리 IP]] · [[cs/network/nms/collection/discovery/lag|LAG]]에 정리했다.
