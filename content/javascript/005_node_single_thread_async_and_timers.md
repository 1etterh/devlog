---
title: 싱글 스레드 Node에서 async 작업과 타이머는 어디서 도는가
type: question
tags: [question, nodejs, event_loop, libuv, thread_pool, async_await, timers, cpu_profile]
draft: true
---

## 의문

[[004_what_cpu_profile_shows|CPU 프로파일]]을 읽다가, 네트워크를 기다린 시간이 함수가 아니라 `(idle)`로 찍힌다는 걸 알았다. 그러자 두 가지가 궁금해졌다.

1. Node는 싱글 스레드라는데, async로 맡긴 작업은 그럼 **다른 CPU에서 실행될 수도 있는가?**
2. 기다려 주는 스레드가 따로 없다면, `setTimeout`의 **타이머는 시간을 누가 어떻게 재는가?**

## 답 1 — async는 스레드를 만들지 않는다

처음엔 "async를 쓰면 일이 다른 곳으로 넘어간다"고 생각했다. 실제 기준은 **async를 썼느냐가 아니라 그 작업을 누가 하느냐**다. `async`/`await` 자체는 스레드를 하나도 만들지 않는다.

| 작업 | 실제로 하는 곳 | 다른 코어에서 동시에? |
|---|---|---|
| 내 JS 코드 — `async` 함수 본문, `await` 다음 줄, Promise 콜백 | 메인 스레드 | ❌ |
| `setTimeout` · `setImmediate` | 이벤트 루프 (스레드 없음) | ❌ |
| 네트워크 — `http` · `net` · `fetch` | OS 커널의 비동기 I/O(epoll · kqueue · IOCP) | 커널이 처리, 기다리는 스레드 없음 |
| `fs` · `dns.lookup` · `crypto.pbkdf2` · `zlib` 비동기 버전 | libuv 스레드 풀 (기본 4개) | ✅ |
| GC 일부 · JIT 최적화 컴파일 | V8 보조 스레드 | ✅ |
| `worker_threads` · `child_process` · `cluster` | 별도 스레드 · 프로세스 | ✅ JS를 병렬로 돌리는 유일한 방법 |

"싱글 스레드"는 **JS를 실행하는 스레드가 하나**라는 뜻이다. 프로세스 안의 스레드는 여러 개이고, 맡긴 일의 결과를 처리하는 콜백만은 항상 메인 스레드로 돌아온다.

```mermaid
sequenceDiagram
    participant M as 메인 스레드 (JS)
    participant L as 이벤트 루프 (libuv)
    participant P as 스레드 풀
    participant K as OS 커널
    M->>L: fs.readFile 요청
    L->>P: 파일 읽기 맡김 (다른 코어 가능)
    M->>L: socket.write 요청
    L->>K: 비동기 I/O 등록 (스레드 없음)
    Note over M: 그동안 다른 JS 실행
    P-->>L: 읽기 끝
    K-->>L: 소켓 준비됨
    L->>M: 콜백 / Promise resolve
```

그래서 계산을 async 함수로 감싸도 메인 스레드를 막는다.

```js
async function sum() {
  let s = 0
  for (let i = 0; i < 1e10; i++) s += i // 이 동안 다른 요청 전부 멈춤
  return s
}
```

`async`는 "기다리는 동안 메인 스레드를 놓아줄 수 있다"는 표시일 뿐이다. 기다릴 I/O가 없으면 동기 코드와 같고, 계산을 다른 코어로 보내려면 `worker_threads`가 필요하다.

"다른 CPU"라는 표현도 정확하지 않다. 어느 코어에서 도는지는 OS 스케줄러가 정하고, 메인 스레드도 코어 사이를 옮겨 다닌다. 물어야 할 것은 "다른 **스레드**냐"이고, 다른 스레드여야 여러 코어를 **동시에** 쓸 수 있다.

## 답 2 — 타이머는 시간을 세지 않고 커널에 맡긴다

### 만료 시각만 적어 둔다

`setTimeout(fn, 100)`은 카운트다운을 시작하지 않는다. `만료 시각 = 루프의 현재 시각 + 100ms`를 계산해 min-heap(가장 빠른 만료가 맨 위)에 넣을 뿐이다. Node는 지연값이 같은 타이머들을 연결 리스트 하나로 묶고(넣은 순서가 곧 만료 순서), libuv에는 가장 빠른 것 하나만 건다.

### 기다림은 poll의 timeout이다

```mermaid
flowchart TD
    A["반복 시작: 단조 시계를 읽어 캐시"] --> T["timers<br/>만료 시각 ≤ 현재 시각인 타이머 실행"]
    T --> PC["pending callbacks"]
    PC --> POLL["poll<br/>timeout = 가장 빠른 만료 − 현재 시각<br/>epoll_wait / kevent 로 잠듦"]
    POLL --> C["check<br/>setImmediate"]
    C --> CL["close callbacks"]
    CL --> A
```

poll 단계에서 루프는 "가장 빠른 타이머까지 남은 시간"을 I/O 대기 시스템 콜의 **timeout 인자**로 넘기고 잠든다. 커널은 I/O가 오거나 timeout이 지나거나, 먼저 일어난 쪽에서 스레드를 깨운다. 시간을 실제로 재는 것은 커널(과 하드웨어 타이머)이다.

현재 시각은 반복 시작 때 단조 시계(시스템 시간을 바꿔도 거꾸로 가지 않는 시계)에서 한 번만 읽어 캐시한다. 같은 반복 안에서는 시간이 멈춰 있는 셈이다.

### 그래서 지연은 최소값이다

timers 단계는 메인 스레드가 JS를 다 끝내고 루프로 돌아와야 실행된다. JS가 500ms 동안 바쁘면 100ms 타이머는 500ms 뒤에 실행된다. 늦을 수는 있어도 일찍 실행되지는 않는다.

| 상황 | 실제 동작 |
|---|---|
| Node `setTimeout(fn, 0)` | 1ms로 올림 |
| 브라우저에서 5단계 넘게 중첩된 setTimeout | 최소 4ms |
| 브라우저 백그라운드 탭 | 1초 이상으로 묶임 |
| Node 메인 모듈에서 `setTimeout(0)` 대 `setImmediate` | 순서가 매번 다를 수 있음 (반복 시작 때 1ms가 지났는지에 따라) |
| I/O 콜백 안에서 같은 비교 | poll 다음이 check라 항상 `setImmediate`가 먼저 |
| 걸린 타이머 · I/O가 하나도 없음 | 루프가 끝나 프로세스 종료 (`unref()`한 타이머는 붙잡지 않음) |

## 다시 CPU 프로파일로

두 답을 합치면 프로파일에서 `(idle)`이 무엇인지 설명된다.

| 프로파일에 보이는 것 | 실제로 일어난 일 |
|---|---|
| 함수 이름 | 메인 스레드가 JS를 실행함 |
| `(idle)` | 메인 스레드가 poll에서 잠듦 — 그동안 커널 · 스레드 풀이 일하거나, 타이머를 기다림 |
| `(garbage collector)` | GC가 메인 스레드를 멈춤 |

- 응답이 느린데 프로파일은 대부분 `(idle)` → JS가 아니라 I/O 대기나 스레드 풀 줄 서기(동시에 4개가 넘는 `pbkdf2` 등)를 의심한다
- 타이머가 늦게 실행됨 → 그 사이를 차지한 JS 함수가 프로파일에 그대로 보인다

브라우저도 같은 구조다. JS 실행 · 레이아웃 · 그리기는 메인 스레드, `fetch`의 네트워크는 네트워크 프로세스, 화면 합성은 compositor · GPU 쪽이 맡고, JS를 병렬로 돌리려면 Web Worker를 쓴다.
