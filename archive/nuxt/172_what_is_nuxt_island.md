---
title: Nuxt island(서버 컴포넌트)란 무엇인가
type: archive
tags: [archive, nuxt, nuxt_island, server_components]
draft: true
---

**Nuxt island는 컴포넌트 하나만 서버에서 HTML로 렌더링해 받아 오고, 브라우저에서는 hydrate하지 않는 기능입니다.** 페이지 전체가 아니라 섬(island) 하나만 서버에서 그린다고 해서 이런 이름이 붙었습니다. Astro의 islands와 같은 발상이고, Nuxt에서는 "서버 컴포넌트"라고도 부릅니다.

## 동작 방식

```mermaid
sequenceDiagram
  participant B as 브라우저
  participant N as Nitro 서버
  B->>N: GET /__nuxt_island/{컴포넌트}_{hash}.json?props=…
  N->>N: 해당 컴포넌트만 SSR
  N-->>B: { html, head, (slots/clients) }
  B->>B: html을 그대로 꽂음 (JS 번들 없음 · hydrate 없음)
```

- props가 바뀌면 다시 요청해 HTML을 바꿔 끼웁니다.
- 컴포넌트 코드와 그 컴포넌트가 쓰는 무거운 라이브러리(마크다운 파서, 구문 강조 등)가 클라이언트 번들에 들어가지 않습니다.

## 쓰는 법

| 방법 | 설명 |
|---|---|
| `components/Foo.server.vue` | 파일 이름에 `.server`를 붙이면 `<Foo>`가 island로 렌더링됩니다. |
| `<NuxtIsland name="Foo" :props="…" />` | `components/islands/` 아래 컴포넌트를 이름으로 직접 부르는 저수준 방식입니다. |
| `nuxt.config` `experimental.componentIslands` | `true`면 켜지고, `.server.vue`가 있으면 자동으로 켜집니다. `selectiveClient`를 켜면 island 안에서 `nuxt-client` 속성으로 일부 자식만 클라이언트 컴포넌트로 hydrate할 수 있습니다. |

## 비슷한 것과 비교

| 구분 | 렌더 위치 | 클라이언트 JS | 상호작용 |
|---|---|---|---|
| 일반 컴포넌트 (SSR) | 서버 + 브라우저 hydrate | 있음 | 가능 |
| `.client.vue` / `<ClientOnly>` | 브라우저만 | 있음 | 가능 |
| `.server.vue` / `<NuxtIsland>` | 서버만 | 없음 | 불가 (`nuxt-client` 자식만 예외) |

## 제약

- 상태·이벤트 핸들러·`ref` 반응성이 브라우저에서 동작하지 않습니다. 정적인 출력용입니다.
- 렌더링마다 서버 요청이 하나 생기므로 Nitro 서버가 있어야 합니다. 순수 정적 배포(`generate`)에서는 미리 렌더한 것만 쓸 수 있습니다.
- 아직 experimental 플래그 아래에 있는 기능이라 버전마다 세부 동작이 바뀝니다.
