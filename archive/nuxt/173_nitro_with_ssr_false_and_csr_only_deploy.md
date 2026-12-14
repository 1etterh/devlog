---
title: ssr false 여도 Nitro 는 도는가, CSR 만 배포할 수 있는가
type: archive
tags: [archive, nuxt, nitro, spa, static_deploy]
draft: true
---

맞습니다. Nuxt를 서버로 띄우면 Nitro는 항상 함께 올라갑니다. 그리고 CSR만 띄우는 것도 가능하지만, 그때는 Nitro가 없는 정적 배포가 됩니다.

**1. 서버로 띄울 때: Nitro가 항상 돕니다**

`dev`나 `build` → `start`(`node .output/server/index.mjs`)로 띄우면 `ssr: false`여도 Nitro 서버가 돕니다. `ssr: false`는 "페이지를 서버에서 렌더링하지 않는다"는 뜻이지 서버를 없애는 설정이 아닙니다. 이 경우 Nitro가 맡는 일은 다음과 같습니다.
- 빈 SPA 껍데기 HTML과 JS 번들을 내려줍니다.
- `server/` 아래 라우트와 미들웨어를 실행합니다.
- `routeRules`의 proxy를 처리합니다.
- island 엔드포인트(`/__nuxt_island/…`)를 처리합니다.

**2. CSR만 띄울 때: 정적 배포**

`ssr: false` 상태에서 `nuxt generate`를 하면 `.output/public`에 `index.html`과 `200.html`, JS·CSS 파일만 나옵니다. 이 파일들을 nginx나 S3 같은 정적 호스팅에 올리면 Node 프로세스 없이 순수 CSR로 동작합니다. 대신 Nitro가 하던 일이 전부 사라집니다.

| 방식 | Nitro | `server/` | routeRules proxy | island |
|---|---|---|---|---|
| `dev` / `build` + `start` | 돎 | 동작 | 동작 | 동작 |
| `generate` + 정적 호스팅 | 없음 | 없음 | 없음(nginx에서 따로 설정해야 함) | 없음 |

그래서 island에 "Nitro 서버가 있어야 한다"고 한 말은 정확히는 "정적 배포(`generate`)에서는 쓸 수 없다"는 뜻입니다.

**서버 쪽 기능에 기대는 앱은 CSR 전용으로 갈 수 없습니다.** 예를 들어 다음 기능을 Nitro에 두었다면 정적으로 배포하기 전에 nginx나 백엔드로 옮겨야 합니다.
- 서버 미들웨어로 하는 로그인 중계와 refresh 쿠키 저장
- SSE 중계 라우트
- `routeRules` API 프록시
- `server/api/` 아래 가짜 데이터 API
