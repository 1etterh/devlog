---
title: LLDP 이웃 정보는 왜 여러 테이블로 나뉘어 있는가
type: archive
tags: [archive, lldp, snmp, mib, smi, network]
draft: true
---

## 먼저 이름 정리

표준 LLDP-MIB(IEEE 802.1AB)에 있는 이웃(remote) 테이블은 아래 넷이다. `lldpRemAddrTable`이라는 테이블은 표준에 없다 — `lldpRemManAddrTable`을 줄여 부른 이름이거나 다른 자료의 표기로 보인다. 그래서 실제로 나뉜 것은 `lldpRemTable`과 `lldpRemManAddrTable` 둘(+ 아래 두 개)이다.

| 테이블 | 한 행이 뜻하는 것 | 이웃 하나당 행 수 |
|---|---|---|
| `lldpRemTable` | 이웃 장비 하나 (섀시 ID, 포트 ID, 포트 설명, 시스템 이름·설명, 기능) | 1 |
| `lldpRemManAddrTable` | 그 이웃의 관리 주소 하나 | 0 ~ 여러 개 |
| `lldpRemUnknownTLVTable` | 그 이웃이 보낸, 해석 못 한 TLV 하나 | 0 ~ 여러 개 |
| `lldpRemOrgDefInfoTable` | 그 이웃이 보낸 조직 정의 TLV 하나 | 0 ~ 여러 개 |

## 왜 나누는가

**1. SNMP 테이블은 한 칸에 값 하나만 넣을 수 있다**

SMI(MIB를 적는 문법)의 테이블은 평평하다. 열 하나는 값 하나이고, 배열이나 중첩 구조를 칸에 넣을 수 없다. 그런데 이웃 하나는 관리 주소를 여러 개 알릴 수 있다(LLDP 프레임에 Management Address TLV가 여러 번 들어갈 수 있다 — IPv4 하나, IPv6 하나처럼).

한 테이블에 넣으려면 `manAddr1`, `manAddr2`, … 처럼 열을 미리 정해 두거나(개수 제한이 생긴다), 주소마다 이웃 정보를 통째로 반복한 행을 만들어야 한다(섀시 ID·시스템 이름이 주소 개수만큼 중복된다). 둘 다 나빠서 "1 대 다" 관계를 별도 테이블로 뺀 것이다. 관계형 DB의 정규화와 같은 이유다.

**2. 나뉘어 있어도 합치기는 쉽다 — 인덱스가 이어져 있다**

```
lldpRemTable        인덱스: timeMark . localPortNum . remIndex
lldpRemManAddrTable 인덱스: timeMark . localPortNum . remIndex . addrSubtype . addr
```

관리 주소 테이블의 인덱스 앞 세 칸이 `lldpRemTable`의 인덱스와 똑같다. DB로 치면 외래 키가 기본 키의 앞부분에 들어 있는 것이라, OID 뒤쪽 숫자 앞 세 칸만 맞춰 보면 어느 이웃의 주소인지 바로 안다. 따로 조인 키를 찾을 필요가 없다.

**3. 필요한 것만 읽을 수 있다**

토폴로지 연결만 그릴 때는 `lldpRemTable`만 walk 하면 된다. 관리 주소는 이웃 장비에 접속하거나 다음 탐색 대상을 정할 때만 필요하다. 한 테이블이었다면 매번 전부 읽어야 한다.

**4. 없는 정보가 빈 칸으로 남지 않는다**

관리 주소 TLV는 선택 사항이라 안 보내는 장비도 있다. 테이블이 나뉘어 있으면 그 이웃은 관리 주소 테이블에 행이 없을 뿐이고, 빈 값·가짜 값을 채울 필요가 없다.

**5. 확장을 테이블 추가로 한다**

LLDP-MED, 802.1·802.3 확장 MIB도 같은 인덱스 앞부분을 쓰는 새 테이블을 덧붙이는 방식이다. 기존 테이블을 고치지 않아도 돼서, 확장을 모르는 관리 프로그램도 그대로 동작한다.

## 정리

"관리하기 힘들다"는 느낌은 테이블을 따로따로 읽어서 합쳐야 하기 때문인데, 합치는 키가 OID 인덱스에 이미 들어 있어서 실제 부담은 작다. 반대로 하나로 합쳤다면 주소 개수 제한·값 중복·빈 칸 문제가 생긴다. 로컬 쪽(`lldpLocPortTable` / `lldpLocManAddrTable`)과 다른 MIB(`ifTable` / `ipAddrTable`)도 같은 방식이다.
