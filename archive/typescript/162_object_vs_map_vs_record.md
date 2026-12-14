---
title: TypeScript의 object, Map, Record 차이
type: archive
tags: [archive, typescript, map, record, object_type]
draft: true
---

## 한 줄 요약

| | 정체 | 런타임에 존재? |
|---|---|---|
| `object` (그리고 `{}`·`{ a: string }`) | **타입** — "원시값이 아닌 것" / 객체 모양 | ❌ 타입만 (값은 평범한 JS 객체) |
| `Record<K, V>` | **타입** — "키가 K, 값이 V인 평범한 객체" | ❌ 타입만 (컴파일되면 `{}`) |
| `Map<K, V>` | **JS 내장 클래스** (+ 그 타입) | ✅ 진짜 다른 자료구조 |

핵심: **`object`와 `Record`는 둘 다 "평범한 객체"를 설명하는 타입**이고, **`Map`만 런타임에 다른 물건**이다.

## 1. `object`

```ts
let a: object = { x: 1 }   // OK
a = [1, 2]                 // OK (배열도 객체)
a = () => {}               // OK
a = 1                      // ❌ 원시값 불가
a.x                        // ❌ 무슨 키가 있는지 모름
```

- "원시값(string·number·boolean·null·undefined·symbol·bigint)이 아닌 것"이라는 **아주 넓은 타입**
- 속성 접근이 안 돼서 실제로 쓸 일은 거의 없음 (제네릭 제약 `T extends object` 정도)
- 헷갈리는 친척:
  - `Object` / `{}` — null·undefined만 빼고 **원시값까지** 다 받음 (거의 쓰지 말 것)
  - `{ name: string; age: number }` — 키가 **정해진** 객체 모양. 보통 "객체 타입"이라 하면 이것 (`interface`·`type`)

## 2. `Record<K, V>`

```ts
type Record<K extends keyof any, T> = { [P in K]: T }   // 실제 정의 (매핑 타입)

const score: Record<string, number> = { kim: 90, lee: 80 }
score.park = 70            // OK

type Status = 'up' | 'down'
const color: Record<Status, string> = { up: 'green', down: 'red' }  // 두 키 모두 필수
```

- 그냥 **유틸리티 타입** — 런타임엔 평범한 `{}`
- `{ [key: string]: number }` (인덱스 시그니처)와 사실상 같은 뜻, 더 짧게 쓰는 표기
- **키를 리터럴 유니언으로 주면 "모든 키를 다 채워라"를 강제** — enum·상태별 설정표에 유용 (Record의 진짜 장점)
- 키는 `string | number | symbol`만 가능 (JS 객체 키는 결국 문자열/심볼)

## 3. `Map<K, V>`

```ts
const m = new Map<{ id: number }, string>()
const key = { id: 1 }
m.set(key, 'a')
m.get(key)    // 'a'
m.size        // 1
for (const [k, v] of m) {}   // 삽입 순서 보장
```

- ES2015 **내장 자료구조** — `new`로 만들고 `get/set/has/delete`로 다룸
- 키에 **아무 값이나** (객체·함수·NaN 등) — 객체 키는 참조(===)로 비교
- `size`, 순회, 잦은 추가·삭제에 유리

## 4. Record(평범한 객체) vs Map 비교

| 항목 | `Record` / 객체 | `Map` |
|---|---|---|
| 키 타입 | string · number(→문자열 변환) · symbol | 아무거나 (객체 포함) |
| 크기 | `Object.keys(o).length` | `m.size` |
| 순회 | `Object.entries(o)` | `for...of m` 바로 |
| 순서 | 정수 키는 오름차순 먼저, 나머지 삽입 순 | 항상 삽입 순 |
| 프로토타입 키 충돌 | `toString`·`__proto__` 등 위험 있음 | 없음 |
| JSON | `JSON.stringify` 그대로 됨 | ❌ `{}`가 됨 → `Object.fromEntries(m)` 필요 |
| Vue/Pinia 반응성·직렬화 | 자연스러움 | 되긴 하지만 직렬화·devtools 불편 |
| 잦은 추가/삭제 성능 | 보통 | 유리 |
| 없는 키 조회 타입 | `noUncheckedIndexedAccess` 없으면 `V` (undefined 숨음) | `get()`은 항상 `V \| undefined` (안전) |

## 5. 언제 무엇을

- **키가 미리 정해진 모양** → `interface` / `type { ... }`
- **키 집합이 정해진 유니언, 전부 채워야 함** → `Record<'a'|'b', V>`
- **문자열 키 사전, JSON으로 주고받음 (API 응답·설정)** → `Record<string, V>`
- **객체를 키로, 잦은 추가/삭제, 크기·순서 중요, 메모리 안 캐시** → `Map`
- 그냥 "객체면 아무거나" → `object` (거의 제네릭 제약용)
