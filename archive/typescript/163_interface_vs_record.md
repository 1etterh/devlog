---
title: TypeScript의 interface와 Record 차이
type: archive
tags: [archive, typescript, interface, record, index_signature]
draft: true
---

## 한 줄 요약

| | `interface` | `Record<K, V>` |
|---|---|---|
| 무엇을 표현 | **키마다 이름과 타입이 다른** 객체 모양 | **모든 키의 값 타입이 같은** 객체 (사전·표) |
| 키 | 하나하나 직접 적음 | 타입으로 한꺼번에 (`string`, 유니언) |
| 값 타입 | 키마다 다를 수 있음 | 전부 `V` 하나 |
| 정체 | 선언(declaration) | `type` 별칭 (매핑 타입) |

둘 다 런타임엔 평범한 객체다. 차이는 **"구조체를 설명하느냐, 사전을 설명하느냐"**다.

```ts
interface User {           // 구조체: 키마다 의미·타입이 다름
  id: number
  name: string
  active: boolean
}

type ScoreMap = Record<string, number>   // 사전: 키는 아무 문자열, 값은 다 number
type StatusColor = Record<'up' | 'down', string>  // 표: 정해진 키, 값 타입 동일
```

## 차이점 자세히

### 1. 값 타입이 하나냐 여럿이냐
- `Record`는 값 타입이 `V` 하나뿐이다. `id: number, name: string`처럼 섞인 모양은 Record로 못 쓴다
- 반대로 키가 수백 개인 사전을 interface로 다 적을 수는 없다 → 인덱스 시그니처나 Record

### 2. 키를 "계산"할 수 있느냐
```ts
type Status = 'up' | 'down' | 'unknown'
type Count = Record<Status, number>     // Status에 값이 늘면 자동으로 키 추가·필수화

interface Count2 { [K in Status]: number }  // ❌ interface는 매핑 타입 불가
```
- 키를 유니언·`keyof`에서 뽑아 만드는 건 Record(type)만 된다. 키 목록을 한 곳에서 관리할 수 있다는 것이 Record의 핵심 장점

### 3. 선언 병합 (declaration merging)
```ts
interface Config { a: string }
interface Config { b: number }   // 합쳐져서 { a; b }

type C = Record<'a', string>
type C = ...                     // ❌ 같은 이름 재선언 에러
```
- interface는 같은 이름으로 다시 쓰면 합쳐진다 → 라이브러리 타입 확장(`declare module`)에 쓰임
- Record(type 별칭)는 병합 안 됨

### 4. 확장 방식
```ts
interface Admin extends User { role: string }          // extends
type Admin2 = User & { role: string }                  // type은 교차
interface Dict extends Record<string, number> {}       // interface가 Record를 extends하는 것도 가능
```

### 5. 인덱스 접근 시 안전성
```ts
const u: User = ...
u.nmae   // ❌ 오타를 잡아 줌 (정해진 키만)

const s: Record<string, number> = {}
s.nmae   // ✅ 통과 — 타입은 number 지만 실제론 undefined
```
- `Record<string, V>`는 **아무 키나 허용**하므로 오타를 못 잡고, 없는 키도 `V`로 본다 (`noUncheckedIndexedAccess`를 켜면 `V | undefined`)
- `Record<'a'|'b', V>`처럼 유니언 키면 interface처럼 정해진 키만 허용

### 6. 암묵적 인덱스 시그니처 (자주 걸리는 함정)
```ts
interface Point { x: number; y: number }
type PointT = { x: number; y: number }

const p: Point = { x: 1, y: 2 }
const q: PointT = { x: 1, y: 2 }

const r1: Record<string, number> = p   // ❌ interface는 대입 불가
const r2: Record<string, number> = q   // ✅ type 리터럴은 OK
```
- interface는 **나중에 병합으로 다른 키가 붙을 수 있어서** "모든 키가 number"라고 보장할 수 없다 → `Record<string, …>` 자리에 못 넣는다
- type 리터럴은 닫혀 있어서 암묵적으로 인덱스 시그니처가 있는 것으로 취급된다
- `Record<string, unknown>`을 받는 유틸 함수에 interface 객체를 넘기면 에러가 나는 이유가 이것

## 언제 무엇을

| 상황 | 선택 |
|---|---|
| API 응답 한 건, 엔티티, props처럼 키마다 의미가 다름 | `interface` (또는 `type { ... }`) |
| 라이브러리 타입을 확장해야 함 (`declare module`) | `interface` (병합 필요) |
| 유니언/enum 값마다 같은 타입의 설정을 빠짐없이 | `Record<Union, V>` |
| 키를 모르는 문자열 사전 (id → 객체 캐시 등) | `Record<string, V>` (객체 키·잦은 삭제면 `Map`) |
| `Record<string, unknown>`을 받는 함수에 넘길 모양 | `type` 리터럴 (interface면 대입 에러) |
