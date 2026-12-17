---
title: OpenNMS Topology Map에 노드를 추가하는 방법
type: archive
tags: [archive, opennms, topology, enlinkd, provisioning]
draft: true
---

**Topology Map에서 노드를 직접 그려 넣는 방식이 아닙니다.** OpenNMS에 노드를 등록한 뒤, 맵에서 그 노드를 검색해 포커스에 추가합니다. 연결선은 Enlinkd가 SNMP로 수집한 이웃 정보로 자동으로 그립니다.

### 1. 노드 등록 (requisition)

1. 관리자 설정의 Provisioning Requisitions 화면에서 requisition을 만듭니다.
2. 편집 화면에서 **Add Node**를 누르고 노드 이름과 인터페이스(IP)를 입력합니다. SNMP로 수집할 인터페이스는 SNMP Primary를 `P`로 둡니다.
3. 저장한 뒤 **Synchronize**를 누릅니다. 이걸 눌러야 실제 DB에 반영됩니다.

Quick-Add Node 메뉴도 있지만, 공식 문서가 폐기 예정이라며 권장하지 않습니다. 장비가 많으면 IP 대역을 훑는 Discovery나 REST API를 씁니다.

### 2. 맵에 표시

1. **Topology Map**을 열고 레이어를 Enlinkd(Enhanced Linkd)로 고릅니다.
2. 검색창에서 노드 이름을 찾아 선택하면 포커스에 추가됩니다.
3. **Semantic Zoom Level**로 포커스에서 몇 단계 이웃까지 보일지 정합니다. 0이면 포커스한 노드만, 1이면 바로 옆 이웃까지 보입니다.

### 3. 연결선

| 방법 | 쓰는 경우 |
|---|---|
| 자동 (Enlinkd) | 장비가 LLDP · CDP · OSPF · IS-IS · Bridge MIB를 SNMP로 제공할 때. 프로토콜별 수집은 기본으로 켜져 있음 |
| 수동 (User Defined Links) | 자동으로 안 잡힐 때. REST `POST /api/v2/userdefinedlinks`에 양쪽 노드 ID(`node-id-a`, `node-id-z`) 등을 보냄 |

장비가 아닌 것까지 포함해 맵을 통째로 직접 정의하려면, GraphML 파일을 만들어 `POST /rest/graphml/{이름}`으로 올리면 별도 토폴로지로 추가됩니다.

### 안 보일 때 확인할 것

- **노드가 안 보임**: Synchronize를 했는지, 포커스에 추가했는지, Semantic Zoom Level이 너무 낮지 않은지
- **노드는 있는데 선이 없음**: 노드의 SNMP 설정이 동작하는지, 장비에 LLDP 등이 켜져 있는지, 상대 장비도 노드로 등록돼 있는지, 수집 주기가 한 번 지났는지

requisition 절차, Enlinkd 프로토콜, 링크 · GraphML API는 공식 문서로 확인했습니다. 맵의 검색 · 포커스 조작은 일반 노드 맵을 다룬 문서를 찾지 못해 기존 지식으로 적었으니, 메뉴 이름이나 위치는 버전에 따라 다를 수 있습니다.

출처: [Provision Inventory](https://docs.opennms.com/horizon/latest/operation/quick-start/inventory.html) · [Enlinkd](https://docs.opennms.com/horizon/latest/operation/deep-dive/topology/enlinkd/introduction.html) · [Enlinkd 설정](https://docs.opennms.com/horizon/latest/reference/daemons/daemon-config-files/enlinkd.html) · [User Defined Links](https://docs.opennms.com/horizon/latest/development/rest/user-defined-links.html) · [GraphML](https://docs.opennms.com/horizon/latest/development/topology/graphml.html) · [Semantic Zoom (Business Service Map)](https://docs.opennms.com/horizon/36/operation/deep-dive/bsm/business-service-map.html)
