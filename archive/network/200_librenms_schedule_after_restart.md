---
title: LibreNMS는 재시작해도 6시간 주기를 계산하는가
type: archive
tags: [archive, librenms, discovery, polling, scheduler]
draft: true
---

계산한다. 장비마다 마지막 조사 시각(`last_discovered`)을 DB 에 저장하므로 껐다 켜도 남아 있다.

조사가 시작되는 경우는 둘이다.

| 경우 | 기준 |
|---|---|
| 정해진 시각 | 켠 시점이 아니라 시계 기준 6시간마다(UTC 0 · 6 · 12 · 18시 = 한국 시간 9 · 15 · 21 · 3시) |
| 밀린 장비 | 마지막 조사 후 6시간이 지난 장비는 켜진 뒤 곧바로 조사 |

꺼져 있던 동안의 값은 나중에 채워지지 않는다. 포트 트래픽 같은 그래프는 그 시간만큼 비어 있다.
