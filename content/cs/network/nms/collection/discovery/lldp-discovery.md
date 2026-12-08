---
title: "LLDP로 이웃 알아내기"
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

LLDP(Link Layer Discovery Protocol)는 케이블로 직접 붙은 장비끼리 **자기가 누구이고 어느 포트인지**를 주기적으로 알리는 2계층 프로토콜이다(IEEE 802.1AB). 받은 내용은 장비 안의 이웃 테이블에 쌓이고, NMS는 그것을 [[cs/network/nms/collection/snmp|SNMP]]로 읽어 [[cs/network/nms/data/topology/link|링크]]를 만든다. 이 문서는 **장비끼리 일어나는 일과 이웃 테이블의 내용**을 다룬다. NMS가 그 테이블을 읽어 전체 구성을 그리는 과정은 [[cs/network/nms/collection/discovery/snmp-discovery|SNMP로 네트워크 구성 파악하기]].

## 역할 분담

LLDP와 SNMP는 하는 일이 다르다. LLDP가 이웃 정보를 **장비 안에 쌓고**, SNMP가 그것을 **NMS로 꺼내 온다**.

| | LLDP | SNMP |
|---|---|---|
| 누구와 누구 사이 | 케이블로 직접 붙은 장비끼리 | NMS(매니저) ↔ 장비(에이전트) |
| 계층 · 전송 | 2계층 이더넷 프레임 (EtherType `0x88CC`) | UDP 161 |
| 하는 일 | 자기 정보(장비 · 포트)를 주기적으로 알리고, 받은 것을 이웃 테이블에 저장 | 그 이웃 테이블(LLDP-MIB)을 읽음 |
| 범위 | **바로 옆 장비까지만.** 스위치가 프레임을 다음으로 넘기지 않는다 (목적지 `01:80:C2:00:00:0E`) | IP로 닿는 모든 장비 |
| 출처 | IEEE 802.1AB | RFC 3411 ~ 3418 |

- LLDP는 한 홉만 알기 때문에, 전체 그림은 NMS가 **장비마다 물어서 이어 붙여야** 나온다.
- 광고 주기 기본값은 30초, 이웃 정보 유효 시간(TTL)은 120초다 (IEEE 802.1AB 기본값, 장비 설정으로 바뀜).

```mermaid
sequenceDiagram
    participant N as NMS (수집기)
    participant A as core-01
    participant B as dist-01

    Note over A,B: ① LLDP — 장비끼리, 30초마다
    A->>B: LLDPDU (나는 core-01, 포트 Gi1/0/1)
    B->>A: LLDPDU (나는 dist-01, 포트 Gi1/0/24)
    Note over A: lldpRemTable에 dist-01 저장
    Note over B: lldpRemTable에 core-01 저장

    Note over N,B: ② SNMP — NMS가 물으러 감
    N->>A: WALK lldpRemTable
    A-->>N: Gi1/0/1 건너편 = dist-01 Gi1/0/24
    N->>B: WALK lldpRemTable
    B-->>N: Gi1/0/24 건너편 = core-01 Gi1/0/1
```

## 이웃 테이블 갱신

장비끼리 서로의 표를 고쳐 주는 것이 아니라, **각자 광고를 보내고 받은 쪽이 자기 표를 갱신**한다.

| 항목 | 내용 |
|---|---|
| 광고 주기 | 기본 30초마다 포트별로 자기 정보를 보냄 |
| 유효 시간 (TTL) | 기본 120초. 광고에 실려 온다 |
| 추가 · 갱신 | 광고를 받으면 그 포트의 이웃 항목을 만들거나 고침 |
| 삭제 | TTL 안에 다음 광고가 안 오면 지움. 포트가 내려가거나 상대가 종료 광고(TTL 0)를 보내면 바로 지움 |

출처: IEEE 802.1AB (기본값은 장비 설정으로 바뀐다)

- NMS가 읽는 것은 **그 시점의 스냅샷**이다. 케이블이 바뀐 것을 알려면 NMS도 주기적으로 다시 읽어야 한다.

## lldpRemTable에 양 끝 인터페이스 정보가 있는가

양 끝을 **가리키는 값**은 둘 다 있지만 인터페이스 **정보**는 거의 없다. 이름의 Rem(remote)대로 상대가 알려 온 내용을 담는 표라서, 내 쪽은 "어느 포트에서 들었나"를 가리키는 번호만 있다.

| 끝점 | `lldpRemTable`에 있는 것 | 형태 |
|---|---|---|
| 내 포트 (local) | `lldpRemLocalPortNum` | **인덱스에 든 번호 하나.** 이름도 없다 |
| 상대 장비 (remote) | `lldpRemChassisId`, `lldpRemSysName`, `lldpRemSysDesc`, `lldpRemSysCapEnabled` | 장비 식별자 · 이름 · 설명 · 역할 |
| 상대 포트 (remote) | `lldpRemPortId`, `lldpRemPortDesc` | 포트 식별자 · 설명 문자열 |

들어 있지 않은 것은 그 인터페이스를 가진 장비에서 따로 읽는다.

| 알고 싶은 것 | 어디서 읽나 |
|---|---|
| 내 포트 이름 | **내** `lldpLocPortTable` (`lldpLocPortNum` → `lldpLocPortId`) |
| 내 포트의 속도 · 상태 · MAC · 카운터 | **내** IF-MIB (`ifXTable`) |
| 상대 포트의 속도 · 상태 · MAC · 카운터 | **상대 장비**에 SNMP로 물어 그쪽 IF-MIB에서 |
| 상대 포트의 `ifIndex` | 상대 장비의 IF-MIB에서 이름으로 찾음 |

```mermaid
flowchart LR
    subgraph A["장비 A (물어본 쪽)"]
        REM["lldpRemTable<br/>localPortNum · remChassisId · remPortId"]
        LOC["lldpLocPortTable<br/>포트 번호 → 이름"]
        IFA["ifXTable<br/>속도 · 상태 · 카운터"]
    end
    subgraph B["장비 B (상대)"]
        IFB["ifXTable<br/>속도 · 상태 · 카운터"]
    end
    REM -- "localPortNum" --> LOC
    LOC -- "이름으로 맞춤" --> IFA
    REM -- "remChassisId로 장비 찾고<br/>remPortId를 이름으로 맞춤" --> IFB
```

링크 하나를 채우는 순서.

| 단계 | 읽는 곳 | 얻는 것 |
|---|---|---|
| 1 | A의 `lldpRemTable` | "A의 포트 번호 N ↔ 섀시 X의 포트 Y" |
| 2 | A의 `lldpLocPortTable` | 번호 N의 포트 이름 |
| 3 | A의 `ifXTable` | 그 포트의 속도 · 상태 |
| 4 | 섀시 X(= 장비 B)의 `ifXTable` | 포트 Y의 속도 · 상태 |

- `lldpRemTable`은 **"무엇과 무엇이 이어졌나"** 만 알려 준다.
- 상대 장비가 SNMP에 응답하지 않으면 4단계를 못 한다 → 상대 끝점은 포트 이름만 아는 채로 남는다 ([[cs/network/nms/collection/discovery/snmp-discovery#결과|예시]]의 acc-01).
- 속도 · 듀플렉스, VLAN, LAG 같은 선택 항목을 상대가 추가 TLV로 알리면 LLDP 확장 MIB(IEEE 802.1 / 802.3 확장)에 들어온다. 장비마다 지원이 달라 기본으로 기대하기는 어렵다.

## lldpRemTable과 lldpRemManAddrTable 잇기

이웃(`lldpRemTable`)과 그 관리 주소(`lldpRemManAddrTable`)는 **인덱스 앞 세 칸이 같은 줄끼리** 같은 장비다. `lldpRemManAddrTable`은 `lldpRemTable`의 인덱스를 그대로 가져오고 뒤에 주소를 덧붙인 구조라서, 앞 세 칸이 같은 줄끼리 같은 이웃이다.

### 인덱스 구조

| 테이블 | 인덱스 |
|---|---|
| `lldpRemTable` | `lldpRemTimeMark` . `lldpRemLocalPortNum` . `lldpRemIndex` |
| `lldpRemManAddrTable` | `lldpRemTimeMark` . `lldpRemLocalPortNum` . `lldpRemIndex` . `lldpRemManAddrSubtype` . `lldpRemManAddr` |

| 인덱스 칸 | 뜻 |
|---|---|
| `lldpRemTimeMark` | 시간 필터. 보통 `0` |
| `lldpRemLocalPortNum` | 광고를 받은 **내 포트** 번호 |
| `lldpRemIndex` | 그 이웃에 장비가 붙인 **임의 번호** |
| `lldpRemManAddrSubtype` | 주소 종류 (`1` = IPv4, `2` = IPv6) |
| `lldpRemManAddr` | 주소 값 |

출처: IEEE 802.1AB (LLDP-MIB)

- 섀시 ID로 잇는 것이 아니다. `lldpRemManAddrTable`에는 섀시 ID 열이 없다.
- 이웃을 가리키는 키는 `(내 포트 번호, lldpRemIndex)` 쌍이다.

### 주소는 값이 아니라 OID 안에 있다

`lldpRemManAddr`는 인덱스로만 쓰이고 읽을 수 있는 열이 아니다. 그래서 조회 결과의 **값** 칸이 아니라 **OID 뒤쪽**에서 주소를 꺼낸다.

```
LLDP-MIB::lldpRemSysName.0.1.1                     = STRING: dist-01
LLDP-MIB::lldpRemManAddrIfSubtype.0.1.1.1.4.10.0.0.11 = INTEGER: ifIndex(2)
```

| OID 뒤쪽 | `0` | `1` | `1` | `1` | `4` | `10.0.0.11` |
|---|---|---|---|---|---|---|
| 뜻 | timeMark | 내 포트 번호 | remIndex | 주소 종류 (IPv4) | 주소 길이 | 주소 |

앞의 `0.1.1`이 `lldpRemSysName.0.1.1`과 같으므로 "dist-01의 관리 IP는 10.0.0.11"이 된다.

```mermaid
flowchart LR
    R["lldpRemTable<br/>인덱스 0 . 1 . 1<br/>dist-01, Gi1/0/24"]
    M["lldpRemManAddrTable<br/>인덱스 0 . 1 . 1 . 1 . 4 . 10.0.0.11"]
    R -- "앞 세 칸이 같음" --- M
    M --> IP["관리 IP 10.0.0.11"]
```

`lldpRemManAddrTable`의 읽을 수 있는 열은 주소가 아니라 부가 정보다.

| 열 | 뜻 |
|---|---|
| `lldpRemManAddrIfSubtype` | 그 주소가 붙은 상대 인터페이스 번호의 종류 (`ifIndex` 등) |
| `lldpRemManAddrIfId` | 그 인터페이스 번호 |
| `lldpRemManAddrOID` | 관련 OID (대부분 비어 있음) |

### 주의할 점

| 경우 | 내용 |
|---|---|
| 주소가 여러 개 | 이웃 하나에 줄이 여러 개 나온다 (IPv4 + IPv6 등). 1 : N 관계 |
| 주소가 없음 | 상대가 관리 주소를 안 알리면 맞는 줄이 **없다** |
| `lldpRemIndex`는 고정이 아님 | 이웃을 새로 배우면 번호가 바뀐다. 두 테이블은 **같은 폴링 주기에** 읽어서 맞춘다 |
| `lldpRemTimeMark`가 `0`이 아닌 장비 | 맞출 때 이 칸은 무시하고 `(내 포트 번호, lldpRemIndex)`로 비교하는 쪽이 안전하다 |
| 폴링 사이에도 이웃을 따라가려면 | `lldpRemIndex`가 아니라 **섀시 ID + 포트 ID**를 키로 저장한다 |

- 조회 출력은 인덱스 구조를 보이려고 만든 예시다. 관리 주소 자체는 [[cs/network/nms/collection/discovery/management-ip|관리 IP]].

## 같은 장비 쌍에 링크가 여러 개일 때

LLDP 광고는 포트마다 따로 나가고, 받은 쪽은 **어느 포트로 받았는지**와 함께 저장한다. 그래서 이웃 기록 한 줄이 이미 `(내 포트, 상대 장비, 상대 포트)`를 갖고, 링크가 2개면 줄도 2개다.

| 단계 | 일어나는 일 |
|---|---|
| 보낼 때 | 광고를 **포트마다 따로** 만든다. 각 광고에는 "보내는 그 포트"의 ID가 들어간다 |
| 받을 때 | 프레임은 케이블 하나를 타고 **특정 포트 하나**로 들어온다. 장비는 그 포트 번호를 안다 |
| 저장할 때 | 받은 포트 번호를 `lldpRemTable`의 **인덱스**(`lldpRemLocalPortNum`)로 삼아 한 줄을 만든다 |

내 쪽 포트는 광고에 실려 오는 것이 아니라 **받은 자리**로 정해진다.

```mermaid
sequenceDiagram
    participant A1 as A의 Gi1/0/1
    participant A2 as A의 Gi1/0/2
    participant B1 as B의 Gi1/0/5
    participant B2 as B의 Gi1/0/6

    B1->>A1: 나는 B, 포트 Gi1/0/5
    Note over A1: 저장: 내 포트 1 ← B, Gi1/0/5
    A1->>B1: 나는 A, 포트 Gi1/0/1
    Note over B1: 저장: 내 포트 5 ← A, Gi1/0/1
    B2->>A2: 나는 B, 포트 Gi1/0/6
    Note over A2: 저장: 내 포트 2 ← B, Gi1/0/6
    A2->>B2: 나는 A, 포트 Gi1/0/2
    Note over B2: 저장: 내 포트 6 ← A, Gi1/0/2
```

A에 물으면 줄이 두 개 나오고, 인덱스 가운데 숫자가 내 포트 번호다.

```
LLDP-MIB::lldpRemSysName.0.1.1 = STRING: B
LLDP-MIB::lldpRemPortId.0.1.1  = STRING: Gi1/0/5
LLDP-MIB::lldpRemSysName.0.2.1 = STRING: B
LLDP-MIB::lldpRemPortId.0.2.1  = STRING: Gi1/0/6
```

광고는 링크마다 **양방향**으로 오간다.

| 링크 | A가 받는 광고 | A가 아는 것 | B가 받는 광고 | B가 아는 것 |
|---|---|---|---|---|
| A Gi1/0/1 ↔ B Gi1/0/5 | Gi1/0/1로 "B, Gi1/0/5" | Gi1/0/1 ↔ B Gi1/0/5 | Gi1/0/5로 "A, Gi1/0/1" | Gi1/0/5 ↔ A Gi1/0/1 |
| A Gi1/0/2 ↔ B Gi1/0/6 | Gi1/0/2로 "B, Gi1/0/6" | Gi1/0/2 ↔ B Gi1/0/6 | Gi1/0/6으로 "A, Gi1/0/2" | Gi1/0/6 ↔ A Gi1/0/2 |

- 한쪽 장비의 이웃 테이블만 읽어도 양 끝 포트 짝이 나온다. 양쪽을 다 읽는 이유는 짝 찾기가 아니라 **교차 확인**(양쪽 확인 / 한쪽만 확인)이다.

짝이 흐려지는 경우.

| 경우 | 증상 | 대응 |
|---|---|---|
| 사이에 LLDP를 그대로 통과시키는 장비가 있음 (허브, 일부 비관리 스위치 · 미디어 컨버터) | **내 포트 하나에 이웃이 여러 개** 보인다 (인덱스 끝의 `lldpRemIndex`만 다름) | 직접 연결이 아니다. "사이에 보이지 않는 장비가 있음"으로 처리 |
| 상대 포트 ID가 이름이 아님 (MAC · 로컬 번호) | 짝은 맞지만 상대 인터페이스와 바로 못 잇는다 | `lldpRemPortIdSubtype`을 보고 `lldpRemPortDesc`나 MAC으로 상대 IF-MIB와 맞춤 |
| 상대가 모든 포트에 같은 포트 ID를 보냄 (일부 서버 · 가상 스위치 구현) | 줄은 2개인데 상대 포트가 같아 보인다 | 상대 장비 쪽 이웃 테이블로 교차 확인 |
| [[cs/network/nms/collection/discovery/lag\|LAG]]로 묶인 포트 | 문제 없다. LLDP는 논리 포트가 아니라 **물리 구성원 포트마다** 나간다 | 묶음 관계만 LAG MIB에서 따로 읽음 |
| 한쪽 포트만 LLDP 송신 · 수신이 꺼짐 | 그 가닥은 한쪽 기록만 있거나 아예 없다 | "한쪽만 확인"으로 두고 설정 점검 |

## 출처

LLDP는 IETF RFC가 아니라 IEEE 표준이다. 이 문서의 OID와 테이블 이름은 2005년판 LLDP-MIB 기준이다.

| 문서 | 다루는 것 | 원문 |
|---|---|---|
| IEEE Std 802.1AB-2016 (초판 2005, 개정 2009) | LLDP 본문: TLV, 광고 주기, TTL | [IEEE 802.1AB 작업 페이지](https://www.ieee802.org/1/pages/802.1ab.html) · 본문은 [IEEE GET Program](https://standards.ieee.org/products-programs/ieee-get-program/)에서 무료 (로그인 필요) |
| LLDP-MIB (802.1AB-2005, `1.0.8802.1.1.2`) | `lldpLocPortTable`, `lldpRemTable`, `lldpRemManAddrTable` | [LLDP-MIB-200505060000Z.mib](https://www.ieee802.org/1/files/public/MIBs/LLDP-MIB-200505060000Z.mib) |
| LLDP-V2-MIB (802.1AB-2009 이후, `1.3.111.2.802.1.1.13`) | 개정판 MIB. 옛 LLDP-MIB만 구현한 장비가 많다 | [LLDP-V2-MIB-201603110000Z.mib](https://www.ieee802.org/1/files/public/MIBs/LLDP-V2-MIB-201603110000Z.mib) |
| IEEE 802.1 공개 MIB 디렉터리 | 위 MIB와 확장 MIB 전체 | [ieee802.org/1/files/public/MIBs](https://www.ieee802.org/1/files/public/MIBs/) |
