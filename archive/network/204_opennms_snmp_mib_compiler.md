---
title: OpenNMS의 MIB 파일 업로드 기능(SNMP MIB Compiler)
type: archive
tags: [archive, opennms, snmp, mib, snmp_trap]
draft: true
---

**제조사 MIB 파일을 읽어 OpenNMS의 이벤트 정의와 성능 수집 설정을 자동으로 만들어 주는 기능**입니다. 이름은 SNMP MIB Compiler입니다. OpenNMS가 기본으로 모르는 장비의 트랩이나 지표를 추가할 때 씁니다.

MIB는 "이 OID는 CPU 사용률이고 단위는 %"처럼 OID의 이름 · 타입 · 뜻을 적어 둔 사전입니다. 사전만 올린다고 값이 수집되지는 않고, 그 내용으로 설정을 만들어야 합니다.

### 무엇이 만들어지나

| MIB 안의 정의 | 메뉴 | 만들어지는 것 | 효과 |
|---|---|---|---|
| 트랩 (`TRAP-TYPE`, `NOTIFICATION-TYPE`) | Generate Events | 이벤트 정의 | 장비가 보낸 트랩이 숫자 OID 대신 이름 · 설명이 있는 이벤트로 보임 |
| 값 (`OBJECT-TYPE`) | Generate Data Collection | 성능 수집 그룹 | 해당 OID 값을 주기적으로 수집할 수 있음 |

### 사용 순서

1. SNMP MIB Compiler 화면에서 **Upload MIB**로 파일을 올립니다.
2. 파일을 우클릭해 **Compile MIB**를 실행합니다. 다른 MIB를 참조(`IMPORTS`)하는데 그 파일이 없으면 실패하므로, 참조하는 MIB도 같이 올립니다.
3. 컴파일된 MIB를 우클릭해 **Generate Events** 또는 **Generate Data Collection**을 고릅니다.
4. 수집 그룹을 만들었다면 **system definition에 추가**합니다. 어떤 장비(`sysObjectID`)에서 이 그룹을 수집할지 정하는 단계이고, 빠뜨리면 수집되지 않습니다.

### 헷갈리기 쉬운 점

- **장비에는 아무 영향이 없습니다.** 장비에 MIB를 넣는 것이 아니라 OpenNMS 쪽 설정을 만드는 기능입니다.
- **장비가 그 OID를 지원해야 값이 나옵니다.** MIB에 적혀 있어도 장비가 구현하지 않았으면 응답이 없습니다.
- **표준 항목에는 보통 필요 없습니다.** 인터페이스 트래픽(IF-MIB)이나 주요 제조사 장비는 기본 설정에 이미 들어 있습니다.
- **자동 생성 결과는 초안에 가깝습니다.** 이벤트 심각도나 경보로 올릴지 여부, 실제로 수집할 항목은 사람이 다듬어야 합니다.

기능과 메뉴, system definition 추가 단계는 공식 문서 검색 결과로 확인했고, "헷갈리기 쉬운 점"과 `IMPORTS` 설명은 기존 지식으로 적었습니다.

출처: [SNMP MIB Compiler (Horizon 36)](https://docs.opennms.com/horizon/36/operation/deep-dive/admin/mib.html) · [SNMP MIB Compiler (Horizon 30)](https://docs.opennms.com/horizon/30/operation/admin/webui/mib.html)
