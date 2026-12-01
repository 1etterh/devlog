---
title: Symbol은 무엇인가 — 유일한 값을 만드는 원시 타입
type: archive
tags: [archive, javascript, symbol, property_key, well_known_symbol]
draft: true
---

Symbol은 **만들 때마다 유일한 값이 나오는 원시 타입**입니다(ES2015). 주 용도는 다른 키와 절대 겹치지 않는 객체 프로퍼티 키입니다.

```js
const s = Symbol("id")
const t = Symbol("id")

s === t   // false — 설명("id")이 같아도 서로 다른 값
typeof s  // 'symbol'
```

괄호 안의 `"id"`는 디버깅용 설명일 뿐, 값의 동일성과는 무관합니다.

## 프로퍼티 키로 쓸 때

객체의 키가 될 수 있는 것은 문자열과 Symbol 두 가지뿐입니다.

| 구분 | 문자열 키 | Symbol 키 |
| --- | --- | --- |
| 쓰는 법 | `obj.a`, `obj["a"]` | `obj[s]` (대괄호만) |
| 충돌 | 이름이 같으면 덮어씀 | 같은 Symbol 값이 아니면 겹치지 않음 |
| `Object.keys`·`for...in` | 나옴 | 안 나옴 |
| `JSON.stringify` | 나옴 | 키째로 빠짐 |
| 꺼내 보는 법 | — | `Object.getOwnPropertySymbols`, `Reflect.ownKeys` |

```js
const o = { a: 1, [s]: 2 }

Object.keys(o)      // ['a']
JSON.stringify(o)   // '{"a":1}'
Reflect.ownKeys(o)  // ['a', Symbol(id)]
```

- 숨겨지는 것이지 비공개는 아닙니다. `Reflect.ownKeys`로 누구나 꺼낼 수 있습니다.
- 그래서 Symbol 키만 다른 두 객체는 stringify하면 같은 문자열이 됩니다. 값이 Symbol인 경우도 `JSON.stringify({ a: s })`가 `'{}'`로, 키째로 빠집니다.

## 어디에 쓰는가

- **언어가 정해 둔 Symbol(well-known symbol)**: 객체가 언어 기능에 참여하는 방법을 정합니다. 문자열 키였다면 사용자 프로퍼티와 이름이 겹칠 수 있어서 Symbol로 만들었습니다.

  | Symbol | 역할 |
  | --- | --- |
  | `Symbol.iterator` | `for...of`, 전개(`...`)로 순회하는 방법 |
  | `Symbol.asyncIterator` | `for await...of`로 순회하는 방법 |
  | `Symbol.toPrimitive` | 숫자·문자열로 바뀔 때의 값 |
  | `Symbol.toStringTag` | `Object.prototype.toString`의 `[object X]` 이름 |

- **남의 객체에 내 데이터 붙이기**: 라이브러리가 사용자 객체에 표시를 달 때, 기존 프로퍼티와 겹치지 않고 직렬화에도 섞이지 않습니다.
- **`Symbol.for("key")`**: 전역 등록소에서 같은 이름이면 같은 Symbol을 돌려줍니다(`Symbol.for("k") === Symbol.for("k")`는 `true`). 모듈·iframe 사이에서 같은 Symbol을 공유할 때 씁니다.

## 주의할 점

- `new Symbol()`은 `TypeError`입니다. 원시값이라 `new` 없이 `Symbol()`로 만듭니다.
- 문자열로 자동 변환되지 않습니다. `` `${s}` ``나 `s + ""`는 `TypeError`이고, `String(s)`나 `s.description`을 써야 합니다.
- `Set`·`Map`에서는 원시값으로 비교되지만 값마다 유일하므로, 같은 Symbol을 다시 넣을 때만 중복으로 처리됩니다(`new Set([s, t, s]).size`는 2).

## UUID와 비슷한 것인가

"겹치지 않는 값을 하나 만들어 낸다"는 점에서는 맞는 비유입니다. 다만 UUID는 **내용이 있는 문자열**이고, Symbol은 **내용 없이 정체성만 있는 값**이라는 점이 다릅니다.

| 구분 | `crypto.randomUUID()` | `Symbol()` |
| --- | --- | --- |
| 타입 | 문자열 | symbol |
| 유일성 | 확률적 (122비트 난수, 사실상 안 겹침) | 보장 (언어가 매번 새 값을 만듦) |
| 같은 값을 다시 만들기 | 가능 (같은 글자를 쓰면 같은 값) | 불가능 (그 값을 직접 들고 있어야 함) |
| 저장·전송 | 가능 (DB, JSON, 네트워크) | 불가능 (실행 중인 프로그램 안에서만 존재) |
| 객체 키로 쓰면 | 일반 문자열 키 (`Object.keys`·JSON에 나옴) | 숨겨진 키 (안 나옴) |

```js
const id = crypto.randomUUID()
JSON.parse(JSON.stringify({ id })).id === id // true — 글자가 같으면 같은 값

const s = Symbol()
JSON.stringify({ s }) // '{}' — 밖으로 내보낼 방법이 없다
```

더 가까운 비유는 UUID보다 **빈 객체의 참조**입니다. `{} !== {}`처럼 만들 때마다 다른 값이 나오고 내용으로는 비교할 수 없는데, 그걸 프로퍼티 키로 쓸 수 있게 만든 원시값이 Symbol입니다.

그래서 쓰임도 갈립니다.

- **저장하거나 다른 시스템과 주고받는 식별자**: UUID
- **한 실행 안에서 다른 키와 겹치지 않아야 하는 프로퍼티 키**: Symbol

`Symbol.for("key")`만 예외로 이름으로 다시 찾을 수 있지만, 이것도 같은 실행 환경 안의 등록소일 뿐 저장·전송되는 값은 아닙니다.
