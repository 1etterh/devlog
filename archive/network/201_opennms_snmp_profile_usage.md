---
title: OpenNMS 의 SNMP 프로필은 어디에 쓰이나
type: archive
tags: [archive, opennms, snmp, snmp_profile, provisioning]
draft: true
---

OpenNMS 의 SNMP 프로필은 **장비를 등록 · 스캔할 때 맞는 SNMP 접속 정보를 자동으로 찾는 후보 목록**이다. 장비에 직접 지정하는 값이 아니다.

## 동작 순서

1. 장비를 등록하거나 다시 스캔하면(Provisiond) OpenNMS 가 그 IP 에 프로필을 적힌 순서대로 시도한다.
2. 프로필에 필터가 있으면 조건에 맞는 IP 에만 시도한다. 예: `IPADDR IPLIKE 172.1.*.*`, `iphostname LIKE '%opennms%'`
3. SNMP 로 `sysObjectID` 를 물어 처음 응답한 프로필을 고른다.
4. 그 값을 해당 IP 의 SNMP 설정(definition)으로 저장하고, 이후 수집 · 이웃 발견 등 모든 SNMP 통신은 이 설정을 쓴다.

Karaf 셸의 `opennms:snmp-fit` 명령으로 특정 IP 에 어떤 프로필이 맞는지 직접 시험할 수도 있다.

## 비슷한 설정과의 차이

| 설정 | 역할 | 쓰이는 때 |
|---|---|---|
| 기본값(default) | 따로 정한 것이 없는 IP 에 쓰는 값 | 항상 |
| definition | 특정 IP · 대역에 확정된 값 | 실제 SNMP 통신 때마다 |
| **profile** | definition 을 만들기 위한 후보 | 등록 · 스캔 때 |

## 프로필을 장비에 지정하는 방식과의 차이

| | OpenNMS | 장비에 프로필을 지정하는 방식 |
|---|---|---|
| 고르는 주체 | 시스템이 시도해 보고 결정 | 사람이 장비 · 거점에 지정 |
| 저장되는 것 | IP 별 확정 설정 | 어떤 프로필을 쓰는지 |
| 유리한 때 | community 가 섞인 장비를 한꺼번에 등록 | 어떤 자격 증명을 쓰는지 분명히 관리 |

출처: [OpenNMS 문서 — SNMP Profiles](https://docs.opennms.com/horizon/latest/operation/deep-dive/snmp/snmp-profile.html)
