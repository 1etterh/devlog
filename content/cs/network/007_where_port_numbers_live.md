---
title: 포트 번호는 어디에 있나 — 물리 포트·interface·NIC, 그리고 PID가 아닌 이유
type: question
tags: [question, network, port, interface, nic, pid, socket, snmp, docker]
draft: true
---

## 출발한 의문

Docker의 호스트 포트와 컨테이너 포트가 어떻게 다른지에서 시작해 꼬리 질문이 이어졌다. 그 과정에서 세 가지 오해가 드러났다.

| 처음 생각 | 정정된 결론 |
|---|---|
| 0~65535 중에 물리적으로 존재하는 포트가 따로 있다 | **하나도 없다.** 0~65535는 전부 TCP/UDP 헤더에 들어가는 숫자다 |
| NIC는 물리 포트에 꽂혀 있다 | **방향이 반대다.** NIC가 메인보드에 꽂히고, 물리 포트는 NIC에 달린 구멍이다 |
| 프로세스를 구분하는 거라면 PID로 하면 된다 | PID는 OS 안에서만 쓰는 관리 번호다. 포트는 **밖에 알리는 약속된 주소**다 |

"포트"라는 단어가 가리키는 세 가지(물리 포트·논리 포트·포트 번호)와 Docker `-p`는 [[cs/network/002_port_kinds|포트는 세 가지다]]에 정리했다. 이 글은 그 위에서 이어진 질문들을 다룬다.

## 1. 0~65535는 물리 포트가 아니다

0~65535는 TCP/UDP 헤더의 **16비트 필드**(2¹⁶ = 65536개)다. 네트워크 네임스페이스마다, 프로토콜(TCP/UDP)마다 따로 있다. 그래서 호스트에도 65536개가 있고, 컨테이너마다 또 65536개가 있다. 컨테이너 A와 B가 둘 다 80을 열어도 충돌하지 않는 이유다.

번호 범위는 물리·논리를 나누는 게 아니라 **용도를 나누는 관례(IANA)**다.

| 범위 | 이름 | 용도 |
|---|---|---|
| 0 | 예약 | 통신에 쓰지 않음. `bind(0)`은 "OS가 빈 포트를 골라 달라"는 뜻 |
| 1~1023 | well-known | HTTP 80, HTTPS 443, SSH 22, SNMP 161/162. Linux에서는 root 권한 필요 |
| 1024~49151 | registered | MySQL 3306, PostgreSQL 5432 |
| 49152~65535 | dynamic | 클라이언트 쪽 임시 출발지 포트 (Linux 기본값은 32768~60999) |

"PC에 존재하는 포트"라고 할 때 실제로 갈리는 건 **LISTEN 중인 프로세스가 있느냐**다. 열려 있으면 `lsof -iTCP -sTCP:LISTEN`에 나오고, 닫혀 있으면 접속했을 때 RST(connection refused)가 돌아온다.

## 2. interface는 물리 포트보다 넓은 개념이다

NMS에서 말하는 interface는 **장비가 트래픽을 주고받는 접점 단위**다. SNMP IF-MIB `ifTable`의 한 행이 interface 하나이고, `ifIndex`로 구분한다. 물리 포트는 그중 한 종류일 뿐이다.

```mermaid
flowchart TB
  P["포트 번호 :161, :443 (L4)"] --> IP["IP 주소 (L3)"]
  IP -->|IP는 interface에 붙는다| IF["interface (ifIndex)"]
  IF --> PHY["물리 interface: Gi1/0/1 = 물리 포트"]
  IF --> LOG["논리 interface: Vlan10, Loopback0, Port-channel1, Tunnel0"]
  LOG -. "ifStackTable: LAG 아래 물리 포트들" .-> PHY
```

| 종류 | 예 | `ifType` | 물리 구멍 |
|---|---|---|:---:|
| 이더넷 | `Gi1/0/1`, `eth0` | 6 `ethernetCsmacd` | ✅ |
| LAG | `Port-channel1`, `bond0` | 161 `ieee8023adLag` | ❌ |
| VLAN interface | `Vlan10` | 136 `l3ipvlan` 등 | ❌ |
| 루프백 | `Loopback0`, `lo` | 24 `softwareLoopback` | ❌ |
| 터널 | `Tunnel0` | 131 `tunnel` | ❌ |

- 포트 번호는 interface와 직접 연결되지 않는다. **IP가 interface에 붙고, 포트 번호는 그 IP 위에 있다.** interface 하나에 IP를 여러 개 붙일 수도 있다. 이때 각 IP로 서비스가 응답하는지는 데몬이 `0.0.0.0`에 바인딩했는지에 달려 있다
- 물리 부품(섀시·모듈·포트)은 ENTITY-MIB `entPhysicalTable`이 따로 관리하고, `entAliasMappingTable`이 부품과 interface를 이어 준다
- NMS 화면에서 장비의 "포트"는 보통 물리 interface를 뜻하고, 토폴로지의 선은 양 끝 interface를 잇는다 → [[cs/network/nms/data/topology/interface|인터페이스(Interface)]]

## 3. NIC는 포트에 꽂히는 게 아니라 포트를 가진 쪽이다

```mermaid
flowchart LR
  MB["메인보드 (PCIe 슬롯 / 온보드 칩)"] --> NIC["NIC"]
  NIC --> P1["물리 포트 1"] --> IF1["eth0"]
  NIC --> P2["물리 포트 2"] --> IF2["eth1"]
```

- NIC 하나에 포트가 여러 개일 수 있다(듀얼·쿼드 포트). 보통 포트 하나가 OS interface 하나가 된다
- 물리 포트가 없는 NIC도 있다. 무선 NIC는 구멍 대신 안테나를 쓰고(`wlan0`), 가상 NIC는 하드웨어 자체가 없다(VM vNIC, Docker `veth`, VPN `utun0`)
- 컨테이너 안의 `eth0`은 veth 가상 NIC이고, 반대쪽 끝이 호스트의 `docker0` 브리지에 붙는다. 밖으로 나가는 실제 길은 호스트의 진짜 NIC다
- 스위치는 NIC라고 부르지 않는다. 포트는 스위칭 칩(ASIC)이 올라간 본체나 라인카드에 달려 있다

NIC가 받은 프레임이 프로세스까지 가는 과정은 [[cs/network/003_nic_receive|패킷은 NIC에서 프로세스까지 어떻게 가나?]] 참고.

## 4. 왜 PID가 아니라 포트로 구분하나

| 이유 | PID | 포트 |
|---|---|---|
| 상대가 미리 알 수 있나 | 모름. 그 호스트 안에서 그때그때 정해짐 | 앎. 443 같은 관례가 있음 |
| 재시작하면 | 바뀜 | 그대로 |
| 프로세스와의 대응 | 1:1 | N:M. 한 프로세스가 80과 443을 함께 열거나, nginx 워커들이 `SO_REUSEPORT`로 한 포트를 나눠 씀 |
| 연결 전에 존재하나 | 프로세스가 떠 있어야 있음 | OS가 먼저 받아 두고, 접속이 오면 그때 프로그램을 띄울 수 있음(inetd, systemd socket activation) |
| OS 독립성 | OS마다 체계가 다름 | 헤더의 16비트라 어느 OS든 같음 |

포트는 **누가 받는지(프로세스)가 아니라 어느 창구인지(서비스)**를 가리킨다. 택배 주소에 사람 이름 대신 "302호"를 적는 것과 같다. 사는 사람이 바뀌어도 주소는 그대로다.

포트를 프로세스로 바꾸는 일은 커널이 안에서 한다. `포트 → LISTEN 소켓 → 파일 디스크립터 → 프로세스` 순서이고, `lsof -i :443`에 PID가 나오는 이유도 이것이다. 그리고 연결 하나하나는 포트 하나가 아니라 **5-tuple** `(프로토콜, 출발지 IP, 출발지 포트, 목적지 IP, 목적지 포트)`로 구분한다. 443 하나에 연결 수천 개가 붙어도 섞이지 않는 이유다.

## 정리

| 말 | 실체 | 계층 | 어디에 있나 |
|---|---|---|---|
| 포트 번호 | 서비스 창구를 가리키는 16비트 숫자 | L4 | IP 위 (네임스페이스마다) |
| IP 주소 | 장비 안 접점의 주소 | L3 | interface에 붙음 |
| interface | 트래픽이 드나드는 접점 (물리 + 논리) | L2~L3 | OS·장비가 관리 (`ifIndex`) |
| 물리 포트 | 케이블 꽂는 구멍 | L1 | NIC·라인카드에 달림 |
| NIC | 통신 하드웨어 | L1~L2 | 메인보드에 꽂힘 |
| PID | 프로세스 관리 번호 | OS 내부 | 네트워크에 나가지 않음 |

계층 번호는 [[cs/network/001_osi_layers|OSI 7계층과 TCP/IP 4계층]] 참고.
