---
title: LibreNMS의 Device Group이란
type: archive
tags: [archive, librenms, device_group, monitoring]
draft: true
---

Device Group 은 여러 장비를 묶어 이름을 붙인 것이다. 묶음 단위로 화면을 거르고, 알림과 권한을 적용하려고 쓴다. 한 장비가 여러 그룹에 들어갈 수 있다.

만드는 방식은 둘이다.

| 종류 | 장비를 넣는 방법 | 예 |
|---|---|---|
| Static | 직접 고른다 | "핵심 장비" 3대 |
| Dynamic | 조건을 적으면 맞는 장비가 자동으로 들어가고 빠진다 | OS 가 ios 인 장비 |

쓰이는 곳:

- 화면 — 장비 목록, 맵, 대시보드 위젯을 그룹으로 거르기
- 알림 — 알림 규칙을 특정 그룹에만 적용
- 점검 — 점검 시간에 그룹 전체의 알림 멈추기
- 권한 — 사용자에게 그룹 단위로 장비 보기 권한 주기

Location 과의 차이:

| | Device Group | Location |
|---|---|---|
| 뜻 | 목적에 따라 묶은 것 | 장비가 있는 장소 |
| 장비 하나당 | 여러 개 가능 | 최대 하나 |
| 값의 출처 | 사람이 만든다 | 보통 장비의 sysLocation, 직접 지정도 가능 |

Poller Group 은 이름이 비슷하지만 어느 수집 서버가 그 장비를 수집할지 나누는 설정이라 다른 기능이다.
