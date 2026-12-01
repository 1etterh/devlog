---
title: NMS에서 "한 네트워크"를 나누는 기준과 지도 한 장의 노드 수
type: archive
tags: [archive, nms, network_topology, subnet, gateway, sizing]
draft: true
---

## 질문 1 — 한 network를 정의하는 기준이 있으면 노드 수를 추정할 수 있을까? 참고할 자료는?

"한 network"를 정하는 표준 기준은 없다. 벤더마다 다르게 나누고, 그래서 노드 수도 표준값 대신 벤더 문서의 지도 상한과 규모 구분을 참고해야 한다. 아래 수치는 검색 결과 요약에서 가져온 것이고 원문을 직접 열어 확인하지는 않았다.

### NMS가 "한 덩어리"로 묶는 기준

| 기준 | 묶는 단위 | 대략 규모 |
|---|---|---|
| 위치 | 사이트 · 건물 · 층 (지도 한 장 = 한 사이트) | 수십 ~ 수백 대 |
| 계층 구조 | 코어 – 분배 – 액세스 한 블록 | 분배 2대 + 액세스 수 대 ~ 수십 대 |
| L2 / IP | VLAN · 서브넷 (/24면 호스트 254) | 단말 기준이라 장비 수와는 다름 |
| 라우팅 | OSPF area · AS | 라우터 수십 대 |
| 관리 | 고객사 · 조직 · 관리 도메인 | 제각각 |

토폴로지 화면 기준으로는 위치(사이트)와 계층 블록이 가장 가깝다. 건물 한 사이트를 본뜬 샘플(회선 2 → 경계 라우터 2 → 방화벽 2 → 코어 2 → 분배 · 액세스)이 장비 49대였다.

### 참고할 수치

**지도 한 장에 올리는 노드 수**

- HPE/Micro Focus NNMi: Network Overview 지도는 기본으로 연결이 많은 노드 250개까지만 보여 준다. 더 늘리면 노드를 옮길 때 느려지거나 보기 어려워진다고 적혀 있다.
- Nokia NSP: 토폴로지 지도는 지역(region)당 최대 2,000 NE를 권장하고, 다층 지도는 4,000 객체가 권장 상한이다.
- SolarWinds Network Topology Mapper: 2,000 노드가 넘으면 지도 UI가 눈에 띄게 느려질 수 있다고 한다.
- Extreme Site Engine: 커뮤니티 글 제목에 "지도당 100 노드 상한"이 있다. 본문은 확인하지 못했다.

**네트워크 규모 구분 (관리 장비 수)**

- IBM: 소 약 25대, 중 150 ~ 300대, 대 250 ~ 5,000대. 검색 결과에서 표가 깨져 보여서 원문 확인이 필요하다.
- BMC Network Automation: 소 5,000 미만, 중 10,000 미만, 대 25,000 미만. 전사 관리 대수 기준이라 지도 한 장과는 단위가 다르다.

Cisco 캠퍼스 설계 가이드에서 VLAN당 호스트 수나 분배 블록당 액세스 스위치 수의 공식 상한은 찾지 못했다.

### 편집 화면 부하 테스트 규모에 대입

| 장비 수 | 해당하는 상황 |
|---|---|
| 49 · 98 | 건물 한 사이트 |
| 245 | NNMi 기본 상한(250) 수준, IBM 기준 중간 규모 |
| 490 · 980 | 큰 사이트 전체 보기, 벤더 기본값을 넘는 구간 |

"한 화면에 한 network" 가정에서 현실적인 구간은 수십 ~ 1,000대다. 다만 실제 대상의 사이트당 장비 수가 가장 정확한 기준이다.

Sources:

- [NNMi — Reduce the Maximum Number of Nodes Displayed in a Network Overview Map](https://docs.microfocus.com/NNMi/10.30/Content/Administer/NNMi_Deployment/Configuration/Reducing_the_Maximum_Num.htm)
- [Nokia NSP — How do I optimize map performance?](https://documentation.nokia.com/nsp/24-8/NSP_Network_and_Service_Assurance_Guide/mapPerformance.html)
- [Nokia NSP — Scale limits for functions](https://documentation.nokia.com/nsp/25-8/NSP_Planning_Guide/Scale-limits-for-functions.html)
- [SolarWinds Network Topology Mapper — large subnets and discovery](https://documentation.solarwinds.com/en/success_center/ntm/content/ntm_large_subnets_and_discovery.htm)
- [Extreme Networks community — 100 nodes max on map](https://community.extremenetworks.com/t5/extremecloud-iq-site-engine/100-nodes-max-on-map/td-p/21132)
- [IBM — Customer networks compared](https://www.ibm.com/docs/SSSHRK_4.2.0/install/reference/ovr_customernwscompared.htm)
- [BMC Network Automation — environment sizing and scalability](https://docs.bmc.com/docs/cloudlifecyclemanagement/45/planning/sizing-and-scalability-factors-by-environment/bmc-network-automation-environment-sizing-and-scalability)
- [Cisco — Campus LAN and Wireless LAN Solution Design Guide](https://www.cisco.com/c/en/us/td/docs/solutions/CVD/Campus/cisco-campus-lan-wlan-design-guide.html)

## 질문 2 — gateway나 subnet을 기준으로 나눌 수도 있을까?

나눌 수는 있다. 다만 subnet은 장비를 깔끔하게 한 묶음씩 가르지 못해서, 토폴로지 화면의 주 기준보다는 보조 기준(필터 · L3 보기)으로 쓰는 편이 맞다. 아래는 일반적인 네트워크 지식으로 답한 것이고 문서를 따로 찾아 확인하지는 않았다.

### subnet 기준

| 항목 | 내용 |
|---|---|
| 얻는 방법 | 관리 IP + 마스크, 또는 SNMP로 인터페이스별 주소(`ipAddrTable` / `ipAddressTable`) |
| 잘 맞는 곳 | 서버 · 단말처럼 IP가 하나인 장비, 자동 탐색 범위 나누기, L3 구성도 |
| 안 맞는 곳 | 라우터 · L3 스위치 · 방화벽(여러 subnet에 걸침), L2 스위치(관리 IP만 있음) |

문제는 두 가지다.

- **여러 subnet에 걸치는 장비**: 라우터나 L3 스위치는 인터페이스마다 다른 subnet에 속한다. "장비 하나 = 묶음 하나"가 안 되므로 "관리 IP의 subnet을 따른다" 같은 규칙을 따로 정해야 한다.
- **관리망 쏠림**: 스위치는 보통 관리 VLAN 하나에 관리 IP를 둔다. 관리 IP 기준으로 나누면 건물 전체 스위치가 한 묶음에 몰려서 실제 구조(층 · 분배 블록)가 드러나지 않는다.

노드 수 추정에도 한계가 있다. /24가 호스트 254개라는 상한은 단말 수이고, NMS가 관리하는 네트워크 장비 수와는 관계가 약하다.

### gateway 기준

기본 게이트웨이는 그 subnet의 L3 인터페이스 주소라서, "같은 gateway를 쓰는 장비"로 묶으면 결과가 subnet 기준과 거의 같다. 다르게 쓸 수 있는 해석은 "gateway 역할 장비(L3 경계) 아래에 달린 장비"로 묶는 것이다.

| 해석 | 결과 | 주의 |
|---|---|---|
| 같은 기본 게이트웨이 주소 | subnet 묶음과 사실상 동일 | 장비의 기본 경로를 알아야 함(SNMP 라우팅 테이블 `0.0.0.0` 경로) |
| L3 경계 장비 아래 | 분배(L3) 스위치 한 쌍 + 그 아래 액세스 = 계층 블록 | VRRP/HSRP로 이중화돼 있으면 두 대를 한 gateway로 봐야 함 |

두 번째 해석은 코어 – 분배 – 액세스 구조의 "분배 블록"과 같은 단위가 된다. 이 경우는 IP가 아니라 연결(LLDP/CDP 이웃) 정보로 구하는 편이 정확하다.

### 정리

| 기준 | 겹침 없이 나뉘나 | 실제 구조 반영 | 쓰임새 |
|---|---|---|---|
| 사이트 · 위치 | 예 | 물리 위치 | 지도 · 프레임의 주 기준 |
| 계층 블록 (L3 경계 아래) | 대체로 예 | 물리 + 논리 | 프레임 자동 묶기 후보 |
| subnet (관리 IP) | 규칙을 정하면 예 | 약함(관리망 쏠림) | 필터 · 탐색 범위 |
| subnet (전체 인터페이스) | 아니오 | L3 논리 구조 | L3 구성도 |
