---
title: 같은 PC 에서 localhost 로 접속할 때와 내 LAN IP 로 접속할 때 측정 결과가 다를까
type: archive
tags: [archive, localhost, loopback, secure_context, load_test, sse]
draft: true
---

## 질문

부하 테스트 화면을 localhost 로 접속하는 것과 내 IP(192.168.x.x)로 접속하는 것의 결과가 다를까?

## 답변

**같은 PC 의 브라우저로 접속하면 거의 같다. 다른 기기에서 IP 로 접속하면 달라진다.**

### 같은 PC 에서 접속할 때

| 항목 | localhost | 192.168.x.x | 차이 |
|---|---|---|---|
| 네트워크 경로 | 루프백 | 자기 IP 로 보내도 OS 가 루프백으로 처리 (Wi-Fi 를 안 탐) | 거의 없음 |
| SSE 지연 · 수신 간격 | 같음 | 같음 | 없음 |
| FPS · heap · DOM · 반영 시간 | 브라우저 쪽 값 | 같음 | 없음 |
| secure context | ✅ (http 여도 안전한 곳으로 취급) | ❌ (http 라서 아님) | secure context 전용 API(`crypto.randomUUID` · clipboard · `measureUserAgentSpecificMemory` 등)를 쓰면 IP 쪽에서만 막힘. 지금 코드는 그런 API 를 안 써서 해당 없음 |
| origin | 서로 다른 origin | ↔ | localStorage · 캐시가 따로. 측정에는 영향 거의 없음 |

결과를 더 크게 바꾸는 건 접속 주소보다 **dev 서버(HMR · 소스맵 · 개발용 Vue)냐, build 해서 띄운 것이냐**다.

### 다른 기기(폰 · 다른 PC)에서 IP 로 접속할 때

- 실제로 Wi-Fi 를 타므로 지연이 생기고, 흔들림도 커진다
- **"서버 → 수신" 지연(delayMs)은 의미가 없다.** 서버 `Date.now()` 와 브라우저 `Date.now()` 가 서로 다른 기기의 시계라 시간 차이가 섞인다 (같은 PC 에서만 믿을 수 있음)
- FPS · heap · 반영 시간은 그 기기의 CPU · GPU 기준이 된다. 서버 부하와 브라우저 부하를 따로 떼어 볼 때는 오히려 이 방식이 낫다 (같은 PC 면 서버와 브라우저가 CPU 를 나눠 씀)
