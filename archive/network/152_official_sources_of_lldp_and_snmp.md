---
title: LLDP와 SNMP의 공식 출처
type: archive
tags: [archive, lldp, snmp, rfc, ieee_802_1ab, standards]
draft: true
---

둘 다 공식 표준 문서가 있다. LLDP는 IEEE 표준, SNMP는 IETF RFC가 원본이다.

## LLDP

| 대상 | 공식 출처 | 비고 |
|---|---|---|
| 프로토콜 본문 (TLV, 광고 주기 30초, TTL 120초) | IEEE Std 802.1AB (2005 초판 → 2009 → 2016 현행) | IETF RFC가 아니다. IEEE GET Program에서 무료로 받을 수 있다 (계정 로그인 필요) |
| LLDP-MIB (`1.0.8802.1.1.2`, `lldpRemTable` 등) | IEEE 802.1AB-2005 안에 정의 | MIB 파일은 IEEE 802.1 공개 MIB 디렉터리에 있다 |
| LLDP-V2-MIB (`1.3.111.2.802.1.1.13`) | IEEE 802.1AB-2009 이후 | 개정판의 MIB. 장비는 아직 옛 LLDP-MIB만 구현한 경우가 많다 |
| LLDP-MED (IP 전화 등 확장) | ANSI/TIA-1057 | IEEE가 아닌 TIA 표준 |
| CDP | 표준 없음 | 시스코 전용. 근거는 시스코 문서와 CISCO-CDP-MIB뿐 |

## SNMP

| 대상 | 공식 출처 | 비고 |
|---|---|---|
| SNMPv3 구조 · 메시지 · 보안 · PDU · 전송 | RFC 3411 ~ 3418 (묶어서 STD 62) | 현행 인터넷 표준. 3414 = USM, 3415 = VACM, 3416 = PDU, 3417 = 전송(UDP 161 · 162), 3418 = SNMPv2-MIB |
| 전체 개요 | RFC 3410 | Informational. 어떤 RFC가 무엇을 다루는지 안내한다 |
| v1 | RFC 1157 | Historic |
| v2c | RFC 1901 | Historic. 표준으로 승격된 적 없이 널리 쓰인다 |
| MIB 작성 문법 (SMIv2) | RFC 2578 ~ 2580 (STD 58) | SMIv1은 RFC 1155 |
| IF-MIB | RFC 2863 | `ifTable` · `ifXTable` |
| BRIDGE-MIB · Q-BRIDGE-MIB | RFC 4188 · RFC 4363 | MAC 주소 테이블 |
| IP-MIB · IP-FORWARD-MIB | RFC 4293 · RFC 4292 | ARP · 라우팅 테이블 |
| ENTITY-MIB · HOST-RESOURCES-MIB | RFC 6933 · RFC 2790 | 섀시 구성 · 서버 자원 |
| 기업 번호(PEN), SMI 번호, 포트 | IANA 등록부 | `1.3.6.1.4.1.{번호}`의 번호 주인을 확인하는 곳 |
| OID 자체 | ITU-T X.660 (= ISO/IEC 9834-1), 문법 X.680, 인코딩 X.690 | ITU-T 권고는 무료 공개 |

## 찾는 곳

| 원본 | 주소 |
|---|---|
| RFC | `https://www.rfc-editor.org/rfc/rfc3416` (번호만 바꾼다) |
| IEEE 802.1AB | IEEE GET Program (`ieeexplore.ieee.org/browse/standards/get-program/page`) |
| IEEE MIB 파일 | `https://www.ieee802.org/1/files/public/MIBs/` |
| IANA | `https://www.iana.org/assignments/enterprise-numbers/`, `.../smi-numbers/` |
| ITU-T | `https://www.itu.int/rec/T-REC-X.660` |

## 정리한 문서에 대해

- 개념 문서의 출처 칸에 적힌 번호(IEEE 802.1AB, RFC 3411 ~ 3418, RFC 2578, RFC 2863, ITU-T X.660 등)는 위 공식 출처와 같은 문서를 가리킨다. 별도 출처를 새로 찾을 필요는 없다.
- 빠진 것은 두 가지다. 802.1AB의 **판 연도**가 없고(LLDP-MIB OID `1.0.8802.1.1.2`는 2005년판 기준), 원문 **주소**가 없다.
- 표에 적힌 번호가 맞는 문서를 가리키는지만 확인했다. 문장 하나하나를 원문과 대조하지는 않았다.
