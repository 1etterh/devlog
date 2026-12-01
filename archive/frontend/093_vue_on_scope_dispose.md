---
title: Vue onScopeDispose는 무엇인가 — composable의 타이머 정리
type: archive
tags: [archive, vue, composable, effect_scope, on_scope_dispose, memory_leak]
draft: true
---

`onScopeDispose`는 Vue 3.2부터 있는 API다. **지금 활성화된 effect scope가 정리될 때 실행할 콜백을 등록**한다.

## 예시 composable에서 하는 일

```ts
const timer = setInterval(() => {
  states.forEach(step);
  publish();
}, TICK_MS);
onScopeDispose(() => clearInterval(timer));
```

- 이 composable은 대시보드 페이지의 `setup`에서 호출된다. 그래서 이때 활성 scope는 **대시보드 컴포넌트의 scope**다.
- 사용자가 페이지를 떠나 컴포넌트가 언마운트되면 그 scope가 정리되고, 등록해 둔 `clearInterval(timer)`가 실행된다.
- 이게 없으면 페이지를 나간 뒤에도 타이머가 계속 돈다. 아무도 보지 않는 반응형 상태를 주기마다 다시 계산하고, 대시보드에 다시 들어올 때마다 타이머가 하나씩 늘어난다(누수).

즉 **composable이 자기가 만든 부수효과(타이머)를 스스로 치우는 장치**다.

## onUnmounted와 다른 점

| | `onUnmounted` | `onScopeDispose` |
|---|---|---|
| 붙는 곳 | 컴포넌트 인스턴스 | 현재 effect scope |
| 컴포넌트 setup 안에서 | 언마운트 시 실행 | 똑같이 언마운트 시 실행 |
| 컴포넌트 밖 `effectScope().run()` 안에서 | 동작 안 함(경고) | `scope.stop()` 때 실행 |
| 쓰는 곳 | 컴포넌트 코드 | 재사용 composable에 적합 |

composable은 컴포넌트에서도, `effectScope`로 묶은 곳(예: Pinia setup store 내부)에서도 불릴 수 있다. 그래서 컴포넌트에 묶인 `onUnmounted`보다 범용적인 `onScopeDispose`를 쓰는 게 관례다. `watch`·`computed`도 내부적으로 같은 scope에 등록돼 함께 정리된다.

## 주의할 점

활성 scope가 없을 때 부르면 개발 모드에서 경고만 뜨고 콜백은 **등록되지 않는다**. 예를 들어 `setTimeout` 안이나 이벤트 핸들러 안에서 composable을 부르면 타이머가 영영 안 지워진다. 그래서 `setup` 최상단에서 동기적으로 호출해야 한다.
