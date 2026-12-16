---
title: LibreNMS에서 발견한 이웃을 바로 장비로 추가할 수 있는가
type: archive
tags: [archive, librenms, auto_discovery, cdp, lldp]
draft: true
---

이웃 화면에서 바로 추가하는 버튼은 없다. 이웃을 장비로 만드는 길은 자동 발견에 맡기거나, 장비 추가 화면에서 직접 등록하는 것 두 가지다. (26.12.0 소스 기준)

| 방법 | 동작 |
|---|---|
| 자동 발견 | 장비를 발견할 때(기본 6시간마다) CDP/LLDP 이웃 중 등록되지 않은 장비를 자동으로 추가해 본다. 골라서 추가하는 승인 단계는 없다 |
| 직접 추가 | `장비 추가` 화면에 이웃의 IP를 넣는다. `/device/add?hostname=IP`로 열면 주소가 미리 채워진다 |

자동 발견으로 추가되는 조건:

- `autodiscovery.xdp`가 켜져 있다 (기본값 켜짐)
- 이웃의 IP가 `nets`(허용 대역) 안에 있다
- 이웃 이름이 DNS로 풀린다. 안 풀리면 `discovery_by_ip`를 켜야 이웃이 알려 준 관리 IP로 시도한다 (기본값 꺼짐)
- LibreNMS 서버에서 그 IP로 SNMP가 된다

이웃을 장비로 등록하면, 다음 발견 때 이웃 목록의 이름이 그 장비와 연결된다.
