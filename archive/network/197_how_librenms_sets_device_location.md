---
title: LibreNMS에서 장비 위치(Location)를 정하는 방법
type: archive
tags: [archive, librenms, location, sys_location, snmp]
draft: true
---

추가할 수 있다. 다만 위치를 먼저 만들어 두는 화면은 없고, 장비에 위치 이름이 들어오면 자동으로 만들어진다.

| 방법 | 어디서 | 장비 설정 변경 |
|---|---|---|
| 장비의 sysLocation 을 읽어 옴(기본) | 장비에 `snmp-server location 이름` 설정 | 필요 |
| 직접 입력 | 장비 편집 → Override sysLocation 을 켜고 이름 입력 | 필요 없음 |

같은 이름을 넣은 장비들은 같은 위치로 묶인다.

지도에 나오려면 좌표(위도 · 경도)가 있어야 한다.

- 위치 이름 뒤에 좌표를 붙인다: `서울 본사 [37.5665, 126.9780]`
- 또는 Locations 화면에서 그 위치의 좌표를 고친다
- 주소로 좌표를 자동으로 찾으려면 외부 지도 서비스 설정이 필요하다
