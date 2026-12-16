---
title: "SNMP 프로필(SNMP Profile)"
type: reference
tags:
  - reference
  - network
  - nms
  - RFC
  - 참고
draft: false
---

NMS가 장비에 SNMP로 접속할 때 쓰는 정보(버전 · 인증 · 포트 등)를 **이름 붙여 저장해 두고 여러 장비가 함께 쓰는 묶음**. 장비마다 같은 값을 반복해 넣지 않고, 값이 바뀌면 한 곳만 고치려고 쓴다. SNMP 버전과 인증 자체는 [[cs/network/nms/collection/snmp#버전|SNMP › 버전]], 보관 · 노출 방지는 [[cs/network/nms/security/collection#인증 정보 보관|보안 › 인증 정보 보관]].

- **표준 용어가 아니라 NMS 쪽 관리 개념**이다. 제품마다 credential, credential set, 접속 정보 등으로 부른다.
- 매니저(NMS)에만 있다. 장비에는 프로필이 없고, 장비에 설정된 community나 v3 사용자와 **값이 맞아야** 응답을 받는다.

## 표준에서 가장 가까운 개념

RFC 3413은 SNMP 메시지를 "어디로, 어떻게" 보낼지를 Management Target이라 하고 둘로 나눈다. 둘은 N:M이 될 수 있다.

| RFC 3413 | 담는 것 | NMS에서 |
|---|---|---|
| 목적지 정보(`snmpTargetAddrTable`) | 전송 주소, 타임아웃, 재시도 | 장비의 관리 IP |
| SNMP 파라미터(`snmpTargetParamsTable`) | 메시지 버전, 보안 모델, 보안 이름, 보안 레벨 | SNMP 프로필 |

## 담는 정보

| 분류 | 항목 | 설명 | 비밀값 |
|---|---|---|---|
| 공통 | 이름 | 사람이 고를 때 쓰는 구분 이름 | X |
| | 버전 | v1 / v2c / v3 | X |
| | 포트 | 기본 UDP 161. 프로필에 두기도, 장비에 두기도 한다 | X |
| | 타임아웃 · 재시도 | 응답을 기다리는 시간과 다시 묻는 횟수. 수집기 설정에 두기도 한다 | X |
| v1 / v2c | community | 비밀번호 역할 문자열 | **O** |
| v3 | 사용자 이름 | USM 사용자 | X |
| | 컨텍스트 이름 | 장비가 요구할 때만. 보통 비워 둔다 | X |
| | 보안 레벨 | `noAuthNoPriv` / `authNoPriv` / `authPriv` | X |
| | 인증 방식 · 키 | HMAC-SHA 등 | **키 O** |
| | 암호화 방식 · 키 | AES 등. 인증 없이 암호화만 쓸 수는 없다 | **키 O** |

- **관리 IP는 프로필에 넣지 않는다.** 장비마다 다른 값이라 넣으면 여러 장비가 함께 쓸 수 없다([[cs/network/nms/collection/discovery/management-ip|관리 IP]]).
- 수집 주기 · 수집 항목은 "무엇을 얼마나 자주"라서 보통 수집 템플릿이나 정책으로 따로 둔다.

### 상용 NMS의 필드

공식 문서에서 확인한 입력 항목이다. `—`는 확인한 문서에 없다는 뜻이고, 제품의 다른 화면에 있을 수 있다.

| 항목 | [OpManager](https://www.manageengine.com/network-monitoring/help/add-credentials.html) | [PRTG](https://manuals.paessler.com/device_settings.htm) | WhatsUp Gold ([v1](https://docs.ipswitch.com/NM/WhatsUpGold2022/03_Help/1033/41089.htm) · [v2](https://docs.ipswitch.com/NM/WhatsUpGold2022/03_Help/1033/41090.htm) · [v3](https://docs.progress.com/bundle/whatsupgold-install-23-1/page/SNMPv3.html)) | [SolarWinds](https://documentation.solarwinds.com/en/Success_Center/OrionPlatform/Content/Core-SNMP-Credentials-sw3710.htm) | Cisco Catalyst Center ([v2c 읽기](https://cisco-en-programmability.github.io/catalystcenter-ansible/v2.2.2/_sources/plugins/snmpv2_read_community_credential_module.rst.txt) · [v3](https://developer.cisco.com/docs/catalyst-center/credentials/)) |
|---|---|---|---|---|---|
| 저장 단위 | 이름 붙인 접속 정보 | 장비 · 그룹 설정(상속) | 이름 붙인 접속 정보 | v3만 이름 붙인 세트 | 전역 접속 정보 |
| 이름 | O | — (프로필이 따로 없음) | O (유일) | O (v3 세트) | `description`이 이름 겸 설명(v2c) |
| 설명 | O | — | O (선택) | — | `comments` |
| 포트 | O (기본 161) | O (기본 161) | — | — | — |
| 타임아웃 | O (초) | O (초) | — | — | — |
| 재시도 | O | — | — | — | — |
| 읽기 community | O | O (읽기 · 쓰기 구분 없음) | O | O | O (`readCommunity`) |
| 쓰기 community | O (선택) | — | O | — | O (읽기와 별도 항목) |
| v3 사용자 이름 | O | O | O | O | O (`username`) |
| v3 컨텍스트 이름 | O | O (장비가 요구할 때만) | O (선택) | O | — |
| v3 보안 레벨 | — | — (암호화 "None" = authNoPriv) | — | — | O (`snmpMode`) |
| v3 인증 방식 | MD5, SHA | MD5, SHA, SHA-224 ~ 512 | MD5, SHA-1, SHA-256 | O (목록은 문서에 없음) | MD5, SHA (`authType`) |
| v3 암호화 방식 | DES, AES-128 · 192 · 256 | 없음, DES, AES, AES-192 · 256 | DES56, 3DES, AES-128 · 192 · 256 | O (목록은 문서에 없음) | O (`privacyType`) |
| v3 읽기 / 쓰기 분리 | — | — | — | O | — |

- **어디나 있는 것**은 community와 v3의 사용자 · 인증 · 암호화다. 나머지는 제품마다 다르다.
- **포트 · 타임아웃 · 재시도**는 접속 정보에 함께 두는 제품(OpManager)과 인증 값만 두는 제품(WhatsUp Gold)으로 갈린다.
- **v3 보안 레벨**은 따로 묻지 않고 인증 · 암호화를 골랐는지로 정해지는 경우가 많다.
- **컨텍스트 이름**은 한 장비 안에 같은 MIB가 여러 벌 있을 때(VLAN별 테이블 등) 어느 것을 볼지 고르는 값이다(RFC 3411). 대부분 비워 둔다.
- **쓰기용 값**은 NMS가 장비를 바꾸는 기능(포트 끄기 등)에 쓴다. 수집만 하면 필요 없다.
- **MD5 · DES는 옛 장비 호환용**이다. 새로 정한다면 SHA 계열과 AES를 쓴다.

## 장비와의 관계

| 경우 | 관계 | 설명 |
|---|---|---|
| 주기 수집(폴링) | 프로필 1 : 장비 N | 장비 1대는 보통 프로필 하나로 조회한다 |
| 자동 발견 | 발견 작업 1 : 후보 프로필 N | 새 장비에 무엇이 맞는지 몰라 차례로 시도하고, 응답한 하나를 장비에 저장한다 |
| 용도가 여럿 | 용도마다 1 : N | SNMP 조회, SSH 설정 백업처럼 용도별로 접속 정보를 따로 둔다 |

## 정하는 방식

| 방식 | 어떻게 | 장점 | 단점 |
|---|---|---|---|
| 장비마다 직접 입력 | 장비에 값을 저장 | 단순하다 | 값이 바뀌면 모든 장비를 고친다 |
| 공용 프로필 선택 | 장비는 프로필을 참조만 한다 | 한 곳만 고치면 된다 | 잘못 고치면 쓰는 장비 전부가 수집 실패한다 |
| 상속 | 장비에 없으면 그룹 · 사이트, 거기도 없으면 전체 기본값 | 장비를 추가할 때 고를 일이 적다 | 실제로 쓰는 값이 어디서 왔는지 보이지 않으면 헷갈린다 |
| 후보를 차례로 시도 | 순서 있는 목록에서 응답하는 것을 찾는다 | 모르는 장비도 자동으로 붙는다 | 느리고, 틀린 값을 여러 장비에 보낸다 |

섞어 쓸 수 있다. 상속의 일반적인 모양은 **가까운 설정이 이긴다**는 것이다.

```mermaid
flowchart LR
  A{"장비에 정한<br/>프로필?"} -->|있음| P["그 프로필로 수집"]
  A -->|없음| B{"그룹 · 사이트<br/>기본값?"}
  B -->|있음| P
  B -->|없음| C{"전체<br/>기본값?"}
  C -->|있음| P
  C -->|없음| N["수집하지 않음"]
```

- "기본값을 따름"과 "수집하지 않음"은 다른 뜻이다. 둘 다 빈 값으로 두면 기본값을 정하는 순간 수집하면 안 되는 장비까지 수집한다.
- 화면에는 실제로 쓰는 프로필과 **출처**(장비 · 그룹 · 전체)를 함께 보이는 게 좋다.

### 제품 예

| 제품 | 방식 |
|---|---|
| [PRTG](https://manuals.paessler.com/inheritance_of_settings.htm) | 상속. 장비 트리의 위쪽 설정을 물려받고 어느 단계에서든 덮어쓴다 |
| [LibreNMS](https://docs.librenms.org/Extensions/Auto-Discovery) | 기본 접속 정보 목록을 새 장비마다 순서대로 시도한다. 버전을 섞을 수 있다 |
| [SolarWinds](https://documentation.solarwinds.com/en/Success_Center/OrionPlatform/Content/Core-SNMP-Credentials-sw3710.htm) | 저장한 v3 접속 정보 세트를 골라 쓴다. 발견할 때는 자주 쓰는 것을 목록 위에 두라고 권한다 |
| [Zabbix](https://www.zabbix.com/documentation/8.0/en/manual/config/items/itemtypes/snmp) | 호스트의 SNMP 인터페이스에 버전 · community · 포트를 둔다. 값은 매크로로 공유한다 |

제품 세부는 버전마다 다를 수 있다.

## 발견할 때

[[cs/network/nms/collection/discovery/lldp-discovery|LLDP]] 이웃 정보는 상대의 이름 · 관리 주소 등을 알려 주지만 **어떤 접속 정보를 써야 하는지는 알려 주지 않는다.** 그래서 이웃을 더 따라가려면 맞는 프로필이 있어야 하고, 없으면 그 장비에서 발견이 멈춘다.

- 허용한 IP 대역 안에서만 시도한다. v1 / v2c community는 평문이라 모르는 장비에 보내면 그대로 새어 나간다.
- 틀린 community에는 장비가 보통 응답하지 않아 타임아웃까지 기다린다 → 후보 수 × 재시도만큼 느려진다.
- 실패한 시도는 장비에 `authenticationFailure` trap이나 로그로 남을 수 있다([[cs/network/nms/data/monitoring/event|이벤트]]). 시도 횟수를 제한한다.

## 운영에서 챙길 것

| 상황 | 주의 |
|---|---|
| 값 교체 | 장비와 NMS를 함께 바꿔야 한다. 순서가 어긋난 동안은 수집이 실패한다. 장비에 새 값을 먼저 추가하고 NMS를 바꾼 뒤 옛 값을 지우면 끊김이 없다 |
| 삭제 | 쓰는 장비나 기본값으로 건 곳이 있으면 막거나, 대신 쓸 프로필을 정하게 한다 |
| 수집 실패 | ping O · SNMP X면 장비 장애가 아니라 접속 정보 · ACL 문제일 수 있다([[cs/network/nms/collection/ping#NMS에서 쓰는 방식\|ping]]) |
| 저장 전 확인 | `sysName.0`이나 `sysObjectID.0`을 한 번 읽어 보면 값이 맞는지 바로 안다 |
| 공유 범위 | 하나를 전 장비에 쓰면 한 번 새면 전부 열린다. 사이트 · 장비군별로 나누는 절충이 흔하다 |
| 권한 | 수집에는 읽기 전용이면 충분하다. 쓰기 권한이 있는 값은 넣지 않는다 |

## 출처

"SNMP 프로필"을 정의한 표준은 없다. 표준은 가까운 개념과 인증 항목만 다루고, 필드 구성은 제품 문서를 따랐다(2026-12-16 확인). "정하는 방식"의 장단점과 "운영에서 챙길 것"은 특정 문서가 아니라 일반적인 관행을 정리한 것이다.

### 표준

| 문서 | 다루는 것 | 원문 |
|---|---|---|
| RFC 3411 | SNMP 구조: 보안 이름 · 보안 레벨 · 컨텍스트 | [rfc3411](https://www.rfc-editor.org/rfc/rfc3411) |
| RFC 3413 | Management Target, `snmpTargetAddrTable`, `snmpTargetParamsTable` | [rfc3413](https://www.rfc-editor.org/rfc/rfc3413) |
| RFC 3414 | USM: v3 사용자 · 인증 · 암호화 | [rfc3414](https://www.rfc-editor.org/rfc/rfc3414) |

### 제품 문서 (참고, 표준 아님)

| 제품 | 다루는 것 | 원문 |
|---|---|---|
| OpManager | v1/v2 · v3 접속 정보 필드 | [Types of credentials](https://www.manageengine.com/network-monitoring/help/add-credentials.html) |
| PRTG | 장비 설정의 SNMP 필드 | [Device Settings](https://manuals.paessler.com/device_settings.htm) |
| PRTG | 설정 상속 | [Inheritance of Settings](https://manuals.paessler.com/inheritance_of_settings.htm) |
| WhatsUp Gold 2022 | v1 · v2 접속 정보 필드 | [SNMPv1](https://docs.ipswitch.com/NM/WhatsUpGold2022/03_Help/1033/41089.htm) · [SNMPv2](https://docs.ipswitch.com/NM/WhatsUpGold2022/03_Help/1033/41090.htm) |
| WhatsUp Gold 2023.1 | v3 접속 정보 필드 | [SNMPv3](https://docs.progress.com/bundle/whatsupgold-install-23-1/page/SNMPv3.html) |
| SolarWinds Platform | community, v3 접속 정보 세트, 발견할 때 순서 | [SNMP credentials](https://documentation.solarwinds.com/en/Success_Center/OrionPlatform/Content/Core-SNMP-Credentials-sw3710.htm) |
| Cisco Catalyst Center | v3 접속 정보 API, v2c 읽기 · 쓰기 분리 | [Credentials Guide](https://developer.cisco.com/docs/catalyst-center/credentials/) |
| Cisco Catalyst Center (Ansible 모듈 2.2.2) | API 필드 이름과 설명 | [v2c 읽기](https://cisco-en-programmability.github.io/catalystcenter-ansible/v2.2.2/_sources/plugins/snmpv2_read_community_credential_module.rst.txt) · [v3](https://cisco-en-programmability.github.io/catalystcenter-ansible/v2.2.2/_sources/plugins/snmpv3_credential_module.rst.txt) |
| LibreNMS | 기본 접속 정보를 순서대로 시도 | [Auto-Discovery](https://docs.librenms.org/Extensions/Auto-Discovery) |
| Zabbix 8.0 | 호스트 SNMP 인터페이스 필드, 매크로 | [SNMP agent](https://www.zabbix.com/documentation/8.0/en/manual/config/items/itemtypes/snmp) |
