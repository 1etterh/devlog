---
title: LibreNMS에서 링크를 수동으로 추가할 수 있는가
type: archive
tags: [archive, librenms, topology, device_dependency]
draft: true
---

없다. 실제 링크(`links`)를 만드는 곳은 이웃 발견(CDP/LLDP 등) 하나뿐이고, 화면 · API · 명령어 어디에도 수동 추가가 없다. API 도 조회만 된다. DB 에 직접 넣어도 다음 발견 때 실제로 찾은 이웃과 맞추면서 지워진다. (26.12.0 소스 기준)

비슷하게 직접 정할 수 있는 것은 둘이다.

| | Custom Map 선 | Device Dependencies |
|---|---|---|
| 뜻 | 그 지도에 그리는 선 | 상위 장비 → 하위 장비 관계 |
| 포트 | 한쪽만 지정 가능 | 없음 |
| 추가 방법 | 지도 편집 화면 | 화면, API |
| 쓰임 | 트래픽 · 상태 표시 | 상위가 죽으면 하위 알림을 막고, 의존 관계 맵에 표시 |
| `links` 에 들어가나 | 아니오 | 아니오 |
