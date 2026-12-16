---
title: CDP(Cisco Discovery Protocol)란
type: archive
tags: [archive, cdp, lldp, neighbor_discovery]
draft: true
---

CDP(Cisco Discovery Protocol)는 Cisco 장비가 케이블로 직접 연결된 옆 장비에게 "나는 누구이고, 어느 포트로 연결돼 있다"를 주기적으로 알리는 프로토콜이다. 기본으로 60초마다 보내고, 받은 쪽은 180초 동안 새 소식이 없으면 지운다.

알려 주는 정보는 장비 이름, 포트 이름, 관리 IP, 모델, OS 버전 등이다. 2계층에서 동작해서 IP 설정이 없어도 되고, 바로 옆 장비까지만 전달된다.

같은 역할의 표준이 LLDP다.

| | CDP | LLDP |
|---|---|---|
| 만든 곳 | Cisco 전용 | IEEE 표준(802.1AB) |
| 쓰는 장비 | 주로 Cisco | 제조사 무관 |
| Cisco 기본값 | 대부분 켜짐 | IOS 는 대부분 꺼짐 |
| 전송 주기 / 유지 시간 | 60초 / 180초 | 보통 30초 / 120초 |

NMS 는 CDP 를 직접 주고받지 않는다. 장비가 CDP 로 알아낸 이웃 표를 SNMP 로 읽어 와서 연결 관계를 그린다.
