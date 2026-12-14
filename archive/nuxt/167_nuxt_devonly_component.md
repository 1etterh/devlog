---
title: Nuxt의 <DevOnly> 컴포넌트는 언제 쓰나
type: archive
tags: [archive, nuxt, dev_only, build_time, tree_shaking]
draft: true
---

## 한 줄 요약

`<DevOnly>`는 **개발 서버(`nuxt dev`)에서만 렌더링되고, 운영 빌드(`nuxt build`)에서는 안의 내용이 번들에서 아예 빠지는** Nuxt 내장 컴포넌트다. "개발할 때만 보이면 되는 UI"를 감쌀 때 쓴다.

```vue
<template>
  <div>
    <MyPage />

    <DevOnly>
      <!-- 개발 중에만 보임, 운영 번들엔 코드 자체가 없음 -->
      <pre>{{ store.$state }}</pre>
      <button @click="injectMockData">mock 데이터 넣기</button>

      <template #fallback>
        <!-- 운영 빌드에서 대신 렌더링 (선택) -->
      </template>
    </DevOnly>
  </div>
</template>
```

## 언제 쓰나

| 용도 | 예시 |
|---|---|
| 상태 덤프·디버그 패널 | store 상태 `<pre>` 출력, 현재 라우트·쿼리 표시 |
| 테스트용 조작 버튼 | mock 데이터 주입, 강제 에러 발생, SSE 재연결 버튼 |
| 레이아웃 보조 도구 | 그리드 오버레이, 화면 크기(breakpoint) 표시 |
| 개발용 컴포넌트 | 무거운 디버그 라이브러리(뷰어·인스펙터)를 감싸 운영 번들에서 제외 |

핵심은 **"숨김"이 아니라 "제거"**라는 점이다. `v-if="false"`나 CSS로 숨기면 코드는 운영 번들에 남아 용량을 차지하고 소스에서 읽힐 수 있지만, `<DevOnly>` 안의 내용은 빌드 때 트리 셰이킹으로 사라진다.

## 판단 기준은 "빌드 모드"

- `nuxt dev` → 렌더링
- `nuxt build` / `nuxt generate` → 제거 (`#fallback`만 렌더링)
- 런타임 환경 변수(`.env`의 값, `NODE_ENV`를 실행 때 바꾸는 것)로는 켜고 끌 수 없다. **어떤 명령으로 만들었는지**로 정해진다

그래서 "스테이징 서버에서만 보이기" 같은 요구에는 맞지 않는다. 그건 `runtimeConfig` 값 + `v-if`로 해야 한다.

## 비슷한 것들과 비교

| 방법 | 기준 | 운영 번들에 코드가 남나 | 쓰는 곳 |
|---|---|:---:|---|
| `<DevOnly>` | 빌드 모드(dev) | ❌ 제거 | 템플릿 |
| `import.meta.dev` | 빌드 모드(dev) | ❌ 제거 (`if` 블록이 dead code로 빠짐) | `<script>`·composable·서버 코드 |
| `process.dev` | 위와 동일 | ❌ | 구버전 표기 — Nuxt 3.7+에선 `import.meta.dev` 권장 |
| `v-if="isDev"` (runtimeConfig 등) | 런타임 값 | ⭕ 남음 | 환경별로 켜고 끄고 싶을 때 |
| `<ClientOnly>` | 렌더링 위치(서버/클라이언트) | ⭕ 남음 | SSR에서 브라우저 전용 컴포넌트 감싸기 — 개발/운영과 무관 |

템플릿에서는 `<DevOnly>`, 스크립트에서는 `import.meta.dev`로 짝을 맞춰 쓴다고 생각하면 된다.

```ts
if (import.meta.dev) {
  console.log('[debug] SSE payload', payload) // 운영 번들에서 통째로 빠짐
}
```

## 주의할 점

- `<DevOnly>` 안에서 쓰는 컴포넌트·함수가 **밖에서도 쓰이면** 그 코드는 당연히 번들에 남는다. 제거되는 건 감싼 템플릿 부분이다
- 운영에서도 필요한 기능을 실수로 넣으면 `pnpm dev`에선 잘 되다가 빌드 후에만 사라진다 — "운영에서만 안 보이는" 버그의 원인이 될 수 있다
- `ssr: false`인 SPA에서도 그대로 동작한다 (`<ClientOnly>`와 달리 SSR 여부와 관계없음)
