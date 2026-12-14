---
title: .nuxtignore 는 레이어 파일에도 적용되는가
type: archive
tags: [archive, nuxt, nuxt_layers, nuxtignore]
draft: true
---

**네, 적용됩니다.** 단, 경로는 **각 레이어 루트 기준**으로 맞춰집니다. Nuxt 4.6.2 `@nuxt/kit` 의 `isIgnored()` 로 확인했습니다.

```js
// @nuxt/kit — isIgnored(pathname)
nuxt._ignore.add(resolveIgnorePatterns())          // 패턴은 한 번만 모음
cwds = getLayerDirectories(nuxt).map(d => d.root)  // 앱 + 모든 레이어 루트
for (const cwd of cwds) if (pathname.startsWith(cwd)) {
  return nuxt._ignore.ignores(pathname.slice(cwd.length)) // 그 레이어 루트 기준 상대경로로 검사
}

// resolveIgnorePatterns()
nuxt.options.ignore + join(nuxt.options.rootDir, '.nuxtignore') // 앱 루트의 .nuxtignore 만 읽음
```

| 항목 | 동작 |
|---|---|
| 읽는 `.nuxtignore` | **앱(rootDir) 것 하나만**. 레이어 폴더에 둔 `.nuxtignore` 는 안 읽힘 |
| 적용 대상 | 앱 + 모든 레이어의 pages · components · composables · plugins · middleware · server 등 스캔 대상 |
| 패턴 기준 경로 | 파일이 속한 **레이어 루트** 기준. `app/pages/foo.vue` 는 앱의 것과 레이어의 것 둘 다 걸림 |
| `nuxt.config` 의 `ignore` | `.nuxtignore` 와 합쳐져 똑같이 동작. 레이어 `nuxt.config` 의 `ignore` 도 설정 병합으로 들어옴 |

주의할 점:
- 앱 쪽 파일 하나만 빼려고 쓴 패턴이 **같은 상대경로의 레이어 파일까지 빼 버립니다.** 예: `app/pages/board/**` → 레이어의 게시판 페이지도 사라짐
- 반대로 레이어 파일 하나만 콕 집어 빼는 방법은 경로로는 안 됩니다(앱에 같은 경로가 있으면 같이 빠짐). 레이어 파일만 빼려면 `pages:extend` · `components:extend` 같은 훅이나 `app:resolve` 훅(플러그인)에서 경로에 레이어 디렉터리가 들어간 항목만 걸러야 합니다
