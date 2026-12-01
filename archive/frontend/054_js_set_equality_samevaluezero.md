---
title: JS Set은 객체의 동일성을 어떻게 판단하는가
type: archive
tags: [archive, javascript, set, same_value_zero, hash_table]
draft: true
---

**Q**: 브라우저(JS)에서 Set에 들어가는 객체는 어떤 방식으로 같은지 판단하나?

**A**:
- 스펙상 비교 알고리즘은 **SameValueZero** — `===`와 같지만 `NaN`끼리는 같다고 봄 (`+0`/`-0`도 같음)
- 객체는 **참조(identity)**로만 비교. 내용이 같은 `{a:1}` 두 개는 서로 다른 원소
- Java의 `equals()/hashCode()` 같은 사용자 정의 동일성 훅이 없음 → 값 기반 키가 필요하면 문자열 직렬화 키나 `Map<key, obj>` 사용
- V8 내부는 해시 테이블(OrderedHashTable, 삽입 순서 유지). 객체는 처음 해싱될 때 **랜덤 identity hash**를 부여받아 저장, 문자열은 내용 기반 해시(시드 적용)
- Map의 키 비교도 동일하게 SameValueZero

---

**Q**: 그럼 객체를 stringify해서 문자열 Set을 만들었을 때, 같은 key-value 쌍을 가진 객체여도 키 순서가 다르면 다른 원소로 판단되나?

**A**: 네, 다른 원소가 된다. Set은 문자열을 내용으로 비교하는데, `JSON.stringify`는 키를 정렬하지 않고 **객체의 프로퍼티 열거 순서 그대로** 출력하기 때문에 문자열 자체가 달라진다.

```js
const a = JSON.stringify({ a: 1, b: 2 }) // '{"a":1,"b":2}'
const b = JSON.stringify({ b: 2, a: 1 }) // '{"b":2,"a":1}'
new Set([a, b]).size // 2
```

**열거 순서 규칙** (스펙 `OrdinaryOwnPropertyKeys`)

| 순서 | 키 종류 | 정렬 |
|---|---|---|
| 1 | 정수형 키(`'1'`, `'2'`) | 숫자 오름차순 |
| 2 | 그 외 문자열 키 | 넣은 순서 |

- `{ b: 1, 2: 1, a: 1, 1: 1 }` → `'{"1":1,"2":1,"b":1,"a":1}'`
- 그래서 정수형 키만 있는 객체는 넣은 순서가 달라도 같은 문자열이 나온다. 순서 문제는 일반 문자열 키에서만 생긴다

**해결 방법**

| 방법 | 내용 | 비고 |
|---|---|---|
| 식별 필드로 키 만들기 | `` `${o.type}:${o.id}` `` 같은 문자열, 또는 `Map<key, obj>` | 가장 단순하고 빠름. 동일성 기준이 명확할 때 권장 |
| 키 정렬 후 stringify | `Object.keys(o).sort()`로 새 객체를 만들어 직렬화 | 중첩 객체는 재귀로 정렬해야 함 |

```js
const stable = (o) =>
  JSON.stringify(Object.keys(o).sort().reduce((r, k) => ((r[k] = o[k]), r), {}))
new Set([stable({ a: 1, b: 2 }), stable({ b: 2, a: 1 })]).size // 1
```

**stringify 키의 다른 함정** — 순서를 맞춰도 "다른 객체가 같은 문자열"이 되는 경우가 있다

| 값 | 결과 | 영향 |
|---|---|---|
| `undefined`·함수·Symbol 값 | 키째로 빠짐 | `{a: undefined, b: 1}`과 `{b: 1}`이 같아짐 |
| `NaN`·`Infinity` | `null` | `{n: NaN}`과 `{n: null}`이 같아짐 |
| `Date` | ISO 문자열 | 같은 값의 문자열 필드와 구분 안 됨 |
| `Map`·`Set` | `{}` | 내용이 전부 사라짐 |

---

**Q**: 보통 이런 경우는 어떻게 해결하나?

**A**: 실무에서는 객체 전체를 stringify하는 일 자체를 피하는 쪽이 가장 흔하다. "무엇이 같으면 같은 객체인가"를 먼저 정하고, 그 기준 필드만으로 키를 만든다.

| 상황 | 보통 쓰는 방법 | 비고 |
|---|---|---|
| 식별자가 있다 (대부분의 경우) | `id`를 키로 `Map`/`Set` | 가장 흔함. O(n) |
| 필드 몇 개의 조합이 기준 | `` `${a}|${b}` `` 복합 키 문자열 | 구분자가 값에 들어갈 수 없는지 확인 |
| 내용 전체가 기준 (식별자 없음) | 키 정렬 stringify (stable stringify) | 직접 구현하거나 `fast-json-stable-stringify` 같은 라이브러리 |
| 배열이 작고 일회성 | `lodash`의 `uniqWith(arr, isEqual)` | 쌍마다 깊은 비교라 O(n²) |

**1) id 기준 중복 제거** — 가장 흔한 형태

```js
// 같은 id 는 뒤에 온 것이 남는다
const unique = [...new Map(arr.map((o) => [o.id, o])).values()]

// 먼저 온 것을 남기려면
const seen = new Set()
const firsts = arr.filter((o) => !seen.has(o.id) && seen.add(o.id))
```

**2) 내용 전체 기준** — replacer로 중첩까지 키를 정렬

```js
const stable = (v) =>
  JSON.stringify(v, (_, x) =>
    x && typeof x === 'object' && !Array.isArray(x)
      ? Object.keys(x).sort().reduce((r, k) => ((r[k] = x[k]), r), {})
      : x,
  )
stable({ b: { d: 1, c: 2 }, a: 1 }) === stable({ a: 1, b: { c: 2, d: 1 } }) // true
```

- TanStack Query가 query key를 해시할 때 쓰는 방식이 이것이다 — 그래서 `['todos', { status, page }]`와 `['todos', { page, status }]`가 같은 쿼리로 취급된다
- 앞의 `undefined`·`NaN`·`Date` 함정은 그대로 남으므로, 키에 넣는 값은 JSON으로 표현되는 값(문자열·숫자·불리언·null·배열·평범한 객체)으로 제한한다

**언어 차원**: 값 기반 동일성을 주려던 Records & Tuples 제안은 철회됐고, 지금은 사용자 정의 동일성 훅이 없다. 그래서 "키를 직접 만든다"가 표준 해법이다.
