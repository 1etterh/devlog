---
title: 성능 패널에 JS heap 말고 탭 메모리도 넣으면 측정에 도움이 될까
type: archive
tags: [archive, browser_memory, js_heap, performance_measurement, canvas, load_test]
draft: true
---

## 질문

부하 테스트 성능 패널에 탭 메모리도 넣으면 측정에 도움이 될까?

## 답변

**도움은 되지만, 페이지 JS 로는 "탭 메모리" 를 정확히 읽을 수 없어서 패널에 넣기보다 다른 방법이 낫다.**

### 지금 패널의 `JS heap` 이 놓치는 것

패널은 이미 `performance.memory.usedJSHeapSize` 를 1초마다 보여준다. 그런데 이건 **JS 객체만** 센다.

| 메모리 | JS heap 에 잡히나 | 어느 엔진에 큰가 |
|---|:---:|---|
| JS 객체 (상태 · 노드 배열 · 옵션) | ✅ | 둘 다 |
| DOM 노드 자체 (C++ 쪽) | ❌ | DOM 으로 그리는 엔진(노드마다 요소) |
| canvas 백버퍼 · GPU 텍스처 | ❌ | canvas 로 그리는 엔진 |
| 이미지 · 폰트 디코딩 | ❌ | – |

그래서 **canvas 엔진 vs DOM 엔진을 JS heap 으로 비교하면 불공평**하다. canvas 엔진은 그림 메모리가 heap 밖(GPU)에 있어 작게 보이고, DOM 엔진도 노드 실체는 heap 밖이다. 탭 메모리(Chrome 작업 관리자의 "메모리 사용량")가 필요한 이유가 여기 있다.

### 페이지에서 탭 메모리를 읽는 방법이 있나

| 방법 | 잡는 범위 | 문제 |
|---|---|---|
| `performance.memory` (지금) | JS heap | Chrome 전용. 플래그 없으면 값이 뭉툭하게(버킷) 반올림되고 갱신도 드묾 |
| `performance.measureUserAgentSpecificMemory()` | JS + DOM | cross-origin isolation(COOP/COEP 헤더) 필요, GC 를 기다려 결과가 수 초~수십 초 뒤, GPU 는 안 잡음 |
| Chrome 작업 관리자 (Shift+Esc) | 탭 전체 · GPU 메모리 | 사람이 눈으로 읽어야 함 — 코드로 못 가져옴 |

즉 "탭 메모리" 숫자 그대로를 패널에 띄울 API 는 없다.

### 추천

1. **지금 JS heap 을 믿을 수 있게** — Chrome 을 `--enable-precise-memory-info` 로 띄워서 잰다. 이게 없으면 지금 패널 숫자는 거의 안 움직이는 근사값일 수 있다.
2. **절댓값보다 추이** — SSE 를 오래 받는 조회 화면은 "몇 MB 냐" 보다 "10분 · 30분 뒤에 계속 오르냐(누수)" 가 중요하다. 이미 `.data` 기록에 heap 이 들어가니, 시작 · N분 뒤 값을 비교하면 된다.
3. **엔진 비교용 탭 메모리는 손으로** — 같은 장비 수 · 같은 시점(첫 그림 직후, 10분 뒤)에 Chrome 작업 관리자의 "메모리 사용량" · "GPU 메모리" 열을 읽어 적는다. COOP/COEP 까지 붙여 `measureUserAgentSpecificMemory` 를 넣는 건 GPU 도 못 잡는데 손이 많이 가서 얻는 게 적다.
