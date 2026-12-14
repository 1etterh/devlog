---
title: undefined는 값이고 not defined는 에러다
type: archive
tags: [archive, javascript, undefined, reference_error, hoisting, tdz]
draft: true
---

> 질문: undefined는 `x = 10;` 같은 선언 없이 `console.log(x)` 했을 때 나오는 에러인 줄 알았는데?

아닙니다. 둘은 이름이 비슷하지만 다른 것입니다.

- **선언 없이 `console.log(x)`를 하면** `ReferenceError: x is not defined` **에러**가 납니다. `x`라는 칸 자체가 없어서 찾지 못한 경우입니다. 앞 답변 표의 "선언 안 됨"에 해당합니다.
- **`undefined`는 에러가 아니라 값입니다.** 칸은 있는데 아무것도 넣지 않았을 때 JS가 대신 넣어 두는 값입니다.

```js
console.log(x);   // ReferenceError: x is not defined  ← 칸 없음 (에러)

let y;
console.log(y);   // undefined                         ← 칸 있음, 값 안 넣음 (값)
```

"not defined"와 "undefined"가 영어로 비슷해서 많이들 헷갈립니다.

**`undefined`라는 값이 나오는 경우**

| 상황 | 예 | 결과 |
|---|---|---|
| 선언만 하고 값을 안 넣음 | `let y; y` | `undefined` |
| 객체에 없는 속성을 읽음 | `({}).foo` | `undefined` (에러 아님) |
| 함수에 `return`이 없음 | `(() => {})()` | `undefined` |
| 인자를 안 넘김 | `function f(a){ return a } f()` | `undefined` |
| 배열 범위 밖을 읽음 | `[1,2][5]` | `undefined` |

**헷갈리게 만드는 예외 세 가지**

1. **`var` 호이스팅**: 선언보다 먼저 읽어도 에러 대신 `undefined`가 나옵니다. 선언이 위로 끌어올려져 칸은 미리 생기고, 값은 아직 안 들어간 상태이기 때문입니다.
   ```js
   console.log(a); // undefined
   var a = 10;
   ```
2. **`let`/`const`의 TDZ(일시적 사각지대)**: 칸은 미리 생기지만, 선언 줄 전에 접근하면 막힙니다.
   ```js
   console.log(b); // ReferenceError: Cannot access 'b' before initialization
   let b = 10;
   ```
3. **`typeof`**: 선언 안 된 변수에 써도 에러 없이 `"undefined"` 문자열을 돌려줍니다.
   ```js
   typeof zzz; // "undefined"  ← 그래서 "미선언 = undefined"로 오해하기 쉬움
   ```

덧붙여, 질문에 쓰신 `x = 10;`처럼 **선언 없이 대입**만 하면 일반 모드에서는 에러 없이 전역 변수(`window.x`)가 생깁니다. strict 모드(`"use strict"`나 ES 모듈)에서는 `ReferenceError`가 납니다.
