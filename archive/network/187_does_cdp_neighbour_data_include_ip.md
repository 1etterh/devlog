---
title: CDP 이웃 정보에 IP가 들어 있는가 (LibreNMS는 왜 안 보여 주는가)
type: archive
tags: [archive, cdp, lldp, librenms, snmp]
draft: true
---

IP 는 있다. LibreNMS 가 읽기는 하지만 DB 에 저장하지 않아서 화면에 안 보이는 것이다.

| 단계 | IP |
|---|---|
| 라우터의 CDP 이웃 표 (SNMP `cdpCacheAddress`) | 있음 (16진수로 온다) |
| LibreNMS 가 이웃을 발견할 때 | 읽어서 이미 등록된 장비를 찾거나 자동 추가할 때만 쓴다 |
| LibreNMS `links` 테이블 · 이웃 화면 | 없음 (이름, 포트, 플랫폼, 버전만 저장) |

주의할 점:

- IP 는 이웃이 알려 준 주소일 뿐이라, NMS 서버에서 닿는다는 보장은 없다
- 이웃에 IP 설정이 없으면 비어 있을 수 있다. LLDP 도 관리 IP 가 선택 항목이라 빠질 수 있다
