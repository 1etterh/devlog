---
title: null과 undefined는 타입이면서 값인가
type: archive
tags: [archive, javascript, primitive_type, null, undefined, typeof]
draft: true
---

맞습니다. 둘 다 **타입 이름이면서 그 타입의 유일한 값**입니다. Undefined 타입에는 값이 `undefined` 하나, Null 타입에는 값이 `null` 하나뿐이라 타입과 값이 같은 이름으로 불립니다.

원시 타입 7종을 놓고 보면 이 둘만 값이 하나입니다.

| 타입 | 가질 수 있는 값 | `typeof` 결과 |
| --- | --- | --- |
| Undefined | `undefined` 하나 | `'undefined'` |
| Null | `null` 하나 | `'object'` |
| Boolean | `true`, `false` | `'boolean'` |
| Number | 숫자, `NaN`, `±Infinity` | `'number'` |
| BigInt | 임의 크기 정수 | `'bigint'` |
| String | 문자열 | `'string'` |
| Symbol | 유일한 값들 | `'symbol'` |

주의할 점이 두 가지 있습니다.

- **`typeof null`은 `'object'`입니다.** 초기 구현의 버그가 호환성 때문에 그대로 남은 것이고, `null`은 객체가 아니라 원시값입니다. 그래서 null 검사는 `typeof`가 아니라 `x === null`로 합니다.
- **JS 코드에서 타입은 직접 쓸 수 없습니다.** JS에서 `null`·`undefined`라고 쓰면 항상 값이고, 타입은 스펙과 `typeof` 결과로만 드러납니다. `let x: null`이나 `string | undefined`처럼 타입 자리에 쓰는 것은 TypeScript입니다.

두 값의 차이도 같이 정리하면 이렇습니다.

| 구분 | `undefined` | `null` |
| --- | --- | --- |
| 의미 | 값이 아직 없음 (언어가 넣어 줌) | 값이 없다고 명시함 (개발자가 넣음) |
| 생기는 경우 | 초기화 안 한 변수, 없는 프로퍼티, 반환값 없는 함수 | 직접 대입할 때만 |
| 숫자로 바꾸면 | `NaN` | `0` |
| `JSON.stringify` | 키째로 빠짐 | `null`로 남음 |
| 기본 매개변수 | 기본값이 적용됨 | 적용 안 됨 (`null` 그대로) |
| 문법상 | 전역 프로퍼티 이름 (식별자) | 리터럴 (예약어) |

`null == undefined`는 `true`이고 `null === undefined`는 `false`라서, 둘을 한 번에 거를 때 `x == null`을 씁니다.
