---
title: lldpRemTable에는 양 끝 인터페이스 정보가 들어 있는가
type: archive
tags: [archive, network, lldp, snmp, lldp_mib, if_mib]
draft: true
---

**양 끝을 "가리키는 값"은 둘 다 있지만, 인터페이스 "정보"는 거의 없다.** 상대 쪽은 포트 식별자와 설명 두 가지뿐이고, 내 쪽은 인덱스에 든 번호 하나뿐이다.

## 들어 있는 것

| 끝점 | `lldpRemTable`에 있는 것 | 형태 |
|---|---|---|
| 내 포트 (local) | `lldpRemLocalPortNum` | **인덱스에 든 번호 하나.** 이름도 없다 |
| 상대 장비 (remote) | `lldpRemChassisId`, `lldpRemSysName`, `lldpRemSysDesc`, `lldpRemSysCapEnabled` | 장비 식별자 · 이름 · 설명 · 역할 |
| 상대 포트 (remote) | `lldpRemPortId`, `lldpRemPortDesc` | 포트 식별자 · 설명 문자열 |

- 테이블 이름의 Rem(remote)대로 **상대가 알려 온 내용**을 담는 표다. 내 쪽 정보는 "어느 포트에서 들었나"를 가리키는 번호만 있다.
- 상대의 관리 IP는 이 표가 아니라 `lldpRemManAddrTable`에 있다.

## 들어 있지 않은 것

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

## 그래서 링크 하나를 채우려면

| 단계 | 읽는 곳 | 얻는 것 |
|---|---|---|
| 1 | A의 `lldpRemTable` | "A의 포트 번호 N ↔ 섀시 X의 포트 Y" |
| 2 | A의 `lldpLocPortTable` | 번호 N의 포트 이름 |
| 3 | A의 `ifXTable` | 그 포트의 속도 · 상태 |
| 4 | 섀시 X(= 장비 B)의 `ifXTable` | 포트 Y의 속도 · 상태 |

- `lldpRemTable`은 **"무엇과 무엇이 이어졌나"** 만 알려 주고, 각 끝점의 상세는 그 인터페이스를 가진 장비에서 따로 읽는다.
- 상대 장비가 SNMP에 응답하지 않으면 4단계를 못 한다 → 상대 끝점은 포트 이름만 아는 채로 남는다.
- `lldpRemPortId`는 subtype에 따라 인터페이스 이름이 아니라 MAC · 로컬 번호일 수 있다. 그때는 `lldpRemPortDesc`나 MAC으로 상대 IF-MIB와 맞춘다.
- 선택 항목(속도 · 듀플렉스, VLAN, LAG 등)을 상대가 추가 TLV로 알리면 LLDP 확장 MIB(IEEE 802.1 / 802.3 확장)에 들어온다. 장비마다 지원이 달라 기본으로 기대하기는 어렵다.
