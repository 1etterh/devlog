---
title: OpenNMS 는 물리 서버 한 대에 올라간 여러 VM 을 어떻게 관리하나
type: archive
tags: [archive, opennms, vm, vmware, minion, nat, snmp]
draft: true
---

OpenNMS 는 **VM 도 물리 장비와 똑같이 노드 하나로** 관리한다. 물리 서버 한 대에 VM 이 몇 개 있든, VM 마다 IP 가 다르면 각각 따로 등록하면 된다.

## VM 의 네트워크에 따라 다르다

| VM 의 네트워크 | OpenNMS 에서 |
|---|---|
| VM 마다 IP 가 따로 있음(브리지) | IP 별로 노드 등록. 특별한 설정 없음 |
| NAT 뒤에 있고 안쪽에 접근할 수 있는 자리가 있음 | 안쪽에 **Minion** 을 두고 사설 IP 로 등록 |
| NAT 뒤에 있고 공인 IP 하나에 포트만 다름 | 그대로는 안 맞음. SNMP 포트를 IP 기준으로 정하기 때문. 중계를 두어 IP 를 나눔 |

Minion 은 안쪽 네트워크에서 OpenNMS 대신 SNMP · ping 을 보내고 결과를 본체로 전달하는 수집기다. 위치(location)로 구분하므로 위치가 다르면 사설 IP 가 겹쳐도 된다.

## 어느 VM 이 어느 물리 서버에 있는지

SNMP 로 VM 을 하나씩 등록하는 것만으로는 이 관계를 알 수 없다.

- **VMware**: vCenter 에 연결하면 호스트와 VM 을 자동으로 노드로 가져오고, 하이퍼바이저가 가진 성능 지표도 수집한다.
- **그 밖(KVM 등)**: 공식 문서 목록에서 VMware 같은 전용 연동은 찾지 못했다. 등록할 때 부모 노드(`parent-foreign-id` 등)를 사람이 적을 수 있다.

출처: [VMware Handler](https://docs.opennms.com/horizon/latest/reference/provisioning/handlers/vmware.html) · [Minion](https://docs.opennms.com/horizon/latest/deployment/minion/introduction.html)
