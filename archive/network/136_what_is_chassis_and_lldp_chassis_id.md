---
title: 섀시(chassis)란 무엇이고 LLDP 섀시 ID는 무엇을 가리키는가
type: archive
tags: [archive, network, lldp, snmp, chassis_id, entity_mib]
draft: true
---

**섀시(chassis)는 장비의 본체(몸통)** 다. 원래는 부품을 끼우는 금속 틀을 뜻하고, 네트워크에서는 "포트 여러 개를 가진 장비 한 대"를 가리키는 말로 쓴다.

## 장비 구조에서의 위치

```mermaid
flowchart TD
    C["섀시 (본체 1대)"] --> M1["모듈 · 라인카드 (슬롯에 끼움)"]
    C --> PS["전원 · 팬"]
    M1 --> P1["포트 Gi1/0/1"]
    M1 --> P2["포트 Gi1/0/2"]
```

| 용어 | 뜻 | 예 |
|---|---|---|
| 섀시 | 본체. 슬롯 · 전원 · 팬이 달린 틀 | 스위치 1대 |
| 모듈 (라인카드) | 섀시 슬롯에 끼우는 포트 묶음 | 48포트 카드 |
| 포트 | 케이블을 꽂는 구멍 | `Gi1/0/1` |

- 작은 고정형 스위치는 섀시 = 장비 그 자체다. 대형 모듈형 장비에서 "섀시에 라인카드를 끼운다"는 구분이 의미가 있다.
- SNMP의 ENTITY-MIB(RFC 6933)도 구성품 종류를 `chassis` → `module` → `port` 계층으로 나눈다 (`entPhysicalClass`).

## LLDP의 섀시 ID

LLDP에서는 **"이 프레임을 보낸 장비가 누구인가"** 를 섀시 ID로 알린다. 포트 ID가 "어느 포트인가"라면 섀시 ID는 "어느 장비인가"다.

| 항목 | 가리키는 것 | 범위 |
|---|---|---|
| 섀시 ID (`lldpRemChassisId`) | 장비 한 대 | 장비의 모든 포트에서 **같은 값** |
| 포트 ID (`lldpRemPortId`) | 그 장비의 포트 하나 | 포트마다 다름 |

값의 형식은 정해져 있지 않고 subtype으로 알려 준다. **대부분 장비 기본 MAC 주소**(subtype 4)다.

| subtype | 값 형식 |
|---|---|
| 1 chassisComponent | 구성품 이름 (ENTITY-MIB) |
| 2 interfaceAlias | 인터페이스 별칭 |
| 3 portComponent | 포트 구성품 이름 |
| 4 macAddress | MAC 주소 — 가장 흔함 |
| 5 networkAddress | IP 주소 |
| 6 interfaceName | 인터페이스 이름 |
| 7 local | 장비가 정한 임의 값 |

출처: IEEE 802.1AB (LLDP-MIB `LldpChassisIdSubtype`)

## 왜 섀시 ID로 장비를 가리는가

| 후보 | 문제 |
|---|---|
| IP | 장비 하나가 IP를 여러 개 가진다 → 같은 장비가 두 번 등록됨 |
| 이름 (`sysName`) | 중복되거나 설정이 안 돼 있을 수 있다 |
| 섀시 ID | 장비당 하나, 어느 포트로 들어가도 같은 값 |

- 발견 중 "이미 본 장비인가"와, 양쪽 이웃 기록을 링크 하나로 합칠 때 **섀시 ID로 맞춘다.**
- 스택(여러 대를 묶어 한 대처럼 쓰는 구성)은 물리 본체가 여러 개여도 보통 섀시 ID 하나를 알린다 → NMS에서는 노드 1개로 보인다.
- subtype이 MAC이 아닌 장비도 있으므로 비교할 때는 **subtype과 값을 함께** 본다.
