---
title: BPDU는 무엇의 약어인가
type: archive
tags: [archive, bpdu, spanning_tree, stp, layer2, network]
draft: true
---

## 질문

스패닝 트리에서 스위치들이 주고받는 제어 프레임 BPDU는 무엇의 약어인가.

## 답

**Bridge Protocol Data Unit**이다.

| 조각 | 뜻 |
|---|---|
| Bridge | 스위치의 옛 이름. STP 표준(802.1D)이 만들어질 때는 스위치를 브리지라고 불렀고, 그래서 지금도 루트 **브리지**, **Bridge** ID라는 말이 남아 있다 |
| Protocol Data Unit (PDU) | 어떤 프로토콜이 주고받는 데이터 한 덩어리를 가리키는 일반 용어. 이더넷의 PDU는 프레임, IP는 패킷, TCP는 세그먼트 |

합치면 "브리지(스위치)끼리 주고받는 프로토콜 데이터 단위"다.

### 종류

| 종류 | 용도 |
|---|---|
| Configuration BPDU | 루트 브리지 선출과 포트 역할 결정에 쓴다. 원래 STP에서는 루트가 2초마다 만들고 나머지가 전달한다 |
| TCN BPDU (Topology Change Notification) | 토폴로지가 바뀌었음을 루트 쪽으로 알린다 |
| RST BPDU | RSTP용. 모든 스위치가 2초마다 스스로 보내고, 포트 역할 · 합의 플래그가 들어 있다 |

### 실려 있는 것

- 루트 Bridge ID — 보낸 쪽이 루트라고 믿는 스위치
- 루트 경로 비용 — 보낸 쪽에서 루트까지의 비용
- 보낸 쪽 Bridge ID · Port ID
- 타이머 — Hello(2초) · Max Age(20초) · Forward Delay(15초)

목적지는 멀티캐스트 MAC `01:80:C2:00:00:00`이다. 스위치는 이 주소로 온 프레임을 다른 포트로 전달하지 않고 직접 처리하므로, BPDU는 이웃 스위치까지만 간다.
