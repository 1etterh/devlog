---
title: lldpRemTable의 이웃과 lldpRemManAddrTable의 주소가 같은 장비인지 잇는 값
type: archive
tags: [archive, network, lldp, snmp, lldp_mib, table_index]
draft: true
---

**있다. 두 테이블의 인덱스 앞 세 칸이 같다.** `lldpRemManAddrTable`은 `lldpRemTable`의 인덱스를 그대로 가져오고 뒤에 주소를 덧붙인 구조라서, 앞 세 칸이 같은 줄끼리 같은 이웃이다.

## 인덱스 구조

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

## 주소는 값이 아니라 OID 안에 있다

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

## 주의할 점

| 경우 | 내용 |
|---|---|
| 주소가 여러 개 | 이웃 하나에 줄이 여러 개 나온다 (IPv4 + IPv6 등). 1 : N 관계 |
| 주소가 없음 | 상대가 관리 주소를 안 알리면 맞는 줄이 **없다** |
| `lldpRemIndex`는 고정이 아님 | 이웃을 새로 배우면 번호가 바뀐다. 두 테이블은 **같은 폴링 주기에** 읽어서 맞춘다 |
| `lldpRemTimeMark`가 `0`이 아닌 장비 | 맞출 때 이 칸은 무시하고 `(내 포트 번호, lldpRemIndex)`로 비교하는 쪽이 안전하다 |
| 폴링 사이에도 이웃을 따라가려면 | `lldpRemIndex`가 아니라 **섀시 ID + 포트 ID**를 키로 저장한다 |
