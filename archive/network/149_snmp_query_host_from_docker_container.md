---
title: Docker 컨테이너에서 자기가 올라간 호스트를 SNMP로 조회할 수 있는가
type: archive
tags: [archive, snmp, docker, docker_network, network]
draft: true
---

## 질문

수집 서버가 Docker 컨테이너로 돌 때, 그 컨테이너가 자기가 올라가 있는 머신(호스트)의 정보를 SNMP로 조회할 수 있는가?

## 답

가능하다. SNMP는 에이전트의 UDP 161로 패킷을 보내는 것뿐이라, 컨테이너에서 호스트의 `snmpd`까지 IP로 닿기만 하면 다른 장비를 조회하는 것과 똑같다. 호스트 입장에서 컨테이너는 "옆 네트워크에 있는 다른 장비"일 뿐이다.

다만 주소를 `127.0.0.1`로 주면 안 된다. 컨테이너 안의 `127.0.0.1`은 호스트가 아니라 컨테이너 자신이다.

### 호스트를 가리키는 주소

| 컨테이너 네트워크 | 호스트 주소 | 비고 |
|---|---|---|
| bridge (기본) | 브리지 게이트웨이 IP (기본 `172.17.0.1`, compose 네트워크는 그 네트워크의 게이트웨이) | 가장 흔한 방법 |
| bridge + `host.docker.internal` | `host.docker.internal` | Docker Desktop은 기본 제공, Linux는 `extra_hosts: ["host.docker.internal:host-gateway"]` 추가 필요 |
| bridge | 호스트의 LAN IP | 등록 장비 IP와 같은 주소를 쓰고 싶을 때 |
| `network_mode: host` | `127.0.0.1` | 컨테이너가 호스트 네트워크를 그대로 쓰므로 이때만 루프백이 호스트 |

### 호스트 쪽에서 맞춰야 하는 것

1. **snmpd가 떠 있어야 한다** — 호스트에 `snmpd`(net-snmp)가 설치 · 실행 중이어야 한다.
2. **listen 주소** — 배포판 기본 설정은 `agentaddress 127.0.0.1` 인 경우가 많다. 이 상태면 컨테이너에서 오는 패킷을 받지 못한다. `udp:161`(전체) 또는 브리지 IP를 포함하도록 바꾼다.
3. **접근 허용 대역** — `rocommunity <community> <source>` 의 source에 컨테이너 대역(예: `172.17.0.0/16`)이 들어 있어야 한다. 브리지 모드에서 snmpd가 보는 출발지 IP는 컨테이너 IP다.
4. **방화벽** — 호스트 방화벽(ufw · firewalld)이 Docker 브리지에서 들어오는 UDP 161을 막고 있지 않아야 한다.

타임아웃이 나면 대개 2 · 3 · 4 중 하나다. SNMP는 UDP라서 "거부"가 아니라 그냥 응답이 없는 것으로 보인다.

### 주의할 점

- **컨테이너 안에 snmpd를 띄우는 것은 답이 아니다.** 그러면 인터페이스 목록 등이 컨테이너 네임스페이스 기준(veth 하나)으로 나와서 호스트 정보가 아니다.
- **Docker Desktop(macOS · Windows)** 에서는 컨테이너가 실제로는 Linux VM 위에서 돈다. `host.docker.internal`은 VM이 아니라 실제 PC를 가리키므로, PC에 SNMP 에이전트가 떠 있어야 조회된다. 브리지 게이트웨이 IP는 VM을 가리킨다.
- **브리지 IP에만 bind** 하도록 snmpd를 설정하면, 부팅 때 Docker보다 snmpd가 먼저 떠서 bind에 실패할 수 있다. 전체 주소로 listen하고 접근 대역으로 제한하는 편이 단순하다.

### 확인 방법

컨테이너 안에서 직접 쏴 보면 된다.

```bash
docker exec -it <container> snmpget -v2c -c <community> 172.17.0.1 1.3.6.1.2.1.1.1.0
```

`sysDescr`가 돌아오면 경로 · 설정 모두 정상이다.
