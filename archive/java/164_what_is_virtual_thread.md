---
title: 가상 스레드(Virtual Thread)란 무엇인가
type: archive
tags: [archive, java, virtual_thread, concurrency, jdk21]
draft: true
---

## 한 줄 정의

**가상 스레드 = OS 가 아니라 JVM 이 만들고 관리하는 아주 가벼운 스레드.** Java 21 에서 정식 기능이 됐다 (Project Loom).

기존 `Thread` (플랫폼 스레드)는 OS 스레드 1개와 1:1 로 묶여 있다. 가상 스레드는 소수의 OS 스레드 위에 **수천~수백만 개를 올려 돌린다.**

## 왜 필요한가 — "기다리는 스레드" 문제

장비 SNMP 조회처럼 일의 대부분이 **응답 대기**(네트워크·DB I/O)인 작업을 생각해 보면:

- 장비 1대 조회 = 요청 보내고 최대 3초 기다림
- 장비 1000대를 동시에 하려면 스레드 1000개가 필요
- 플랫폼 스레드는 1개당 스택 메모리 ~1MB, 생성·전환 비용이 OS 수준 → 1000개는 부담, 10만 개는 불가능
- 그래서 예전엔 스레드 풀(예: 32개)에 줄 세우거나, 콜백·`CompletableFuture`·리액티브(WebFlux) 같은 복잡한 비동기 코드로 바꿨다

가상 스레드는 **대기하는 동안 OS 스레드를 놓아준다.** 그래서 "그냥 블로킹 코드"를 그대로 쓰면서도 동시 개수를 크게 늘릴 수 있다.

## 동작 원리

```mermaid
flowchart TB
  subgraph JVM
    V1[가상 스레드 1] & V2[가상 스레드 2] & V3[가상 스레드 3] & V4[가상 스레드 ...N]
    subgraph 캐리어["캐리어 스레드 (ForkJoinPool, 보통 CPU 코어 수)"]
      C1[캐리어 1]
      C2[캐리어 2]
    end
  end
  C1 --- OS1[OS 스레드]
  C2 --- OS2[OS 스레드]
  V1 -.올라탐.-> C1
  V2 -.올라탐.-> C2
  V3 -.대기 중: 힙에 보관.-> H[(힙)]
```

1. 가상 스레드가 실행되려면 **캐리어 스레드**(실제 플랫폼 스레드)에 올라탄다 (mount)
2. 블로킹 I/O (소켓 읽기, `sleep`, `Semaphore.acquire`, `Future.get` 등)를 만나면 JVM 이 그 가상 스레드의 스택을 **힙으로 떼어 내고** (unmount) 캐리어를 비운다
3. 비워진 캐리어는 다른 가상 스레드를 실행한다
4. I/O 가 끝나면 가상 스레드는 다시 아무 캐리어에나 올라타 이어서 실행

즉 **OS 스레드는 "실제로 CPU 일을 하는 순간"에만 쓰인다.**

## 플랫폼 스레드 vs 가상 스레드

| 항목 | 플랫폼 스레드 | 가상 스레드 |
|---|---|---|
| 관리 주체 | OS | JVM |
| OS 스레드와 관계 | 1:1 | N:M (많은 가상 → 적은 캐리어) |
| 메모리 | 스택 ~1MB 고정 예약 | 수백 바이트~수 KB, 필요한 만큼 힙에서 늘어남 |
| 생성 비용 | 큼 → 풀로 재사용 | 아주 작음 → **풀 쓰지 말고 작업마다 새로** |
| 동시 개수 | 수천 개가 한계 | 수백만 개 가능 |
| 블로킹 시 | OS 스레드가 같이 멈춤 | 캐리어를 놓아줌 |
| 잘 맞는 일 | CPU 계산 위주 | I/O 대기 위주 (HTTP·DB·SNMP 호출) |
| 만드는 법 | `new Thread()`, `Executors.newFixedThreadPool(n)` | `Thread.ofVirtual().start(...)`, `Executors.newVirtualThreadPerTaskExecutor()` |

## 코드 예

```java
// 작업마다 가상 스레드 1개. try 블록이 닫힐 때 모든 작업이 끝나길 기다린다
try (ExecutorService pool = Executors.newVirtualThreadPerTaskExecutor()) {
    for (Target t : targets) {
        pool.submit(() -> client.probe(t));   // 평범한 블로킹 코드
    }
}
```

## 주의할 점

| 주의 | 이유 · 대처 |
|---|---|
| **동시 개수 제한은 직접** | 가상 스레드는 거의 무한히 만들어지므로, 상대(장비·DB·외부 API)를 보호하려면 `Semaphore(n)` 으로 제한한다. 풀 크기로 제한하던 습관을 Semaphore 로 옮기는 것 |
| **풀링 금지** | 싸게 만들고 버리는 게 전제. 가상 스레드를 풀에 담아 재사용하면 이점이 없다 |
| **CPU 작업엔 이득 없음** | 계산만 하면 캐리어(코어 수)만큼만 돈다. 빨라지는 게 아니라 "대기 중 낭비"가 사라지는 것 |
| **pinning (고정)** | 가상 스레드가 캐리어를 못 놓는 경우. JDK 21~23 에선 `synchronized` 블록 안 블로킹, 네이티브 호출 중 발생 → 캐리어가 막혀 처리량 급감. **JDK 24 (JEP 491) 부터 `synchronized` pinning 은 해결**, 그 전엔 `ReentrantLock` 권장 |
| **ThreadLocal 남용** | 스레드가 수백만 개면 ThreadLocal 값도 그만큼 생긴다. 큰 캐시를 ThreadLocal 에 두지 않는다 (대안: Scoped Values) |
| **DB 커넥션 풀은 그대로 한계** | 가상 스레드 1만 개가 동시에 DB 를 쳐도 커넥션은 풀 크기만큼. 그래서 조회는 동시에, DB 저장은 모아서 차례로 하는 식으로 나누기도 한다 |

## 정리

- 가상 스레드는 **"블로킹 코드를 그대로 두고 동시성만 늘리는"** 도구
- 대기가 긴 I/O 작업을 많이 동시에 할 때 효과가 크다
- 쓰는 법: 작업마다 새로 만들고(`newVirtualThreadPerTaskExecutor`), 상대 보호는 `Semaphore` 로
- 반대로 오래 혼자 도는 전용 작업(주기 실행 루프 등)은 플랫폼 스레드 1개가 더 단순하다
