---
title: 상용 NMS는 SNMP 프로필(credential)과 장비를 몇 대 몇으로 관리하나
type: archive
tags: [archive, snmp, nms, credential, data_modeling]
draft: true
---

**SNMP 조회만 놓고 보면 프로필 1 : 장비 N이 일반적입니다.** 프로필 하나를 여러 장비가 쓰고, 장비 하나는 조회용 프로필을 하나만 씁니다.

| 제품 | 관리 방식 | 관계 |
|---|---|---|
| SolarWinds | 저장해 둔 SNMPv3 credential 세트를 장비 등록 때 선택 | 1 : N |
| OpManager | 저장한 credential을 여러 장비에 연결. 모니터링용과 설정 백업용을 구분 | 용도별로 1 : N |
| PRTG | 별도 프로필 없이 그룹 설정을 장비가 상속하고, 필요하면 장비에서 덮어씀. SNMP 인증 정보는 장비당 하나 | 그룹 1 : 장비 N |
| Zabbix (오픈소스) | 호스트의 SNMP 인터페이스에 IP, 포트, 버전, community를 함께 저장. community는 매크로로 공유 가능 | 인터페이스마다 직접 보유 |

**N:M처럼 보이는 경우**
- **용도가 여럿일 때**: 한 장비에 SNMP, SSH, 설정 백업용 credential이 각각 붙습니다. 장비 전체로는 N:M이지만 용도별로는 여전히 1:N입니다.
- **자동 탐색할 때**: 후보 credential 여러 개를 차례로 시도하고, 성공한 하나를 장비에 저장하는 방식이 흔합니다. 후보 목록은 탐색 작업에 속하고, 저장된 결과는 1:N입니다.

**확인 범위**: SolarWinds에서 장비당 하나라는 점과 자동 탐색 방식은 일반적인 제품 지식이고, 이번 검색에서 공식 문서로 확인하지는 못했습니다. OpManager도 한 장비에 SNMP credential을 둘 이상 연결할 수 있는지는 문서에서 확인되지 않았습니다.

Sources:
- [SolarWinds: SNMP credentials](https://documentation.solarwinds.com/en/Success_Center/OrionPlatform/Content/Core-SNMP-Credentials-sw3710.htm)
- [OpManager: Add credentials](https://www.manageengine.com/network-monitoring/help/add-credentials.html)
- [PRTG: Inheritance of Settings](https://manuals.paessler.com/inheritance_of_settings.htm)
- [PRTG: 한 장비에 다른 community/port](https://helpdesk.paessler.com/en/support/solutions/articles/76000067003-may-i-have-snmp-sensors-in-the-same-device-with-different-community-port)
- [Zabbix: SNMP agent](https://www.zabbix.com/documentation/8.0/en/manual/config/items/itemtypes/snmp)
