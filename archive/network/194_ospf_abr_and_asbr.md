---
title: OSPF의 ABR과 ASBR
type: archive
tags: [archive, ospf, abr, asbr, routing]
draft: true
---

둘 다 OSPF 에서 경계에 있는 라우터를 부르는 이름이다.

| | ABR | ASBR |
|---|---|---|
| 풀이 | Area Border Router | Autonomous System Boundary Router |
| 무엇의 경계 | OSPF 구역(area)과 구역 사이 | OSPF 와 OSPF 바깥 사이 |
| 하는 일 | 한 구역의 경로를 다른 구역에 요약해 알림 | 바깥에서 얻은 경로(고정 경로, BGP 등)를 OSPF 안에 알림 |
| 되는 조건 | 백본인 area 0 을 포함해 둘 이상의 구역에 연결 | 바깥 경로를 OSPF 에 넣도록 설정 |

구역(area)은 라우터가 많을 때 나누는 묶음이다. 라우터가 모두 같은 지도를 가지면 커질수록 계산이 무거워져서, 구역별로 지도를 나눈다. 모든 구역은 area 0 에 이어진다.

한 라우터가 둘 다일 수도 있고, 둘 다 아닐 수도 있다. 둘 다 아니면 한 구역 안에서만 일하는 내부 라우터이며 문제가 아니다.
