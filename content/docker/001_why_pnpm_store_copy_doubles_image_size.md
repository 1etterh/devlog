---
title: 왜 pnpm store를 복사하고 빌드하면 이미지 용량이 2배가 되는가?
type: question
tags: [question, docker, pnpm, image_layer, hard_link, overlayfs, multi_stage_build]
draft: false
---

## 의문

pnpm 의존성이 설치된 이미지(약 1.3GB)에서 store만 다음 스테이지로 복사한 뒤 빌드했더니, 결과 이미지가 2.8GB가 됐다. 내용물은 같은데 왜 거의 2배인가?

```dockerfile
FROM frontend-deps:latest AS builder        # 1.3GB (store + node_modules)

FROM pnpm-node-24:latest AS runner
COPY --from=builder $PNPM_STORE_PATH $PNPM_STORE_PATH
RUN pnpm install --offline && pnpm build    # → 2.8GB
```

## 답: 하드링크는 레이어를 넘지 못한다

pnpm은 패키지 파일을 store에 한 번만 저장하고, `node_modules/.pnpm` 안의 파일은 store 파일의 **하드링크**로 만든다. 하드링크는 같은 데이터에 이름을 하나 더 붙이는 것이므로, 같은 레이어 안에서는 데이터가 1벌만 저장된다.

그런데 store가 `COPY` 레이어에, node_modules가 그 다음 `RUN` 레이어에 생기면 하드링크를 걸 수 없다. 이미지 레이어는 서로 독립된 tar 파일이어서 다른 레이어의 파일과 하드링크로 묶일 수 없기 때문이다. 결국 store 데이터가 RUN 레이어에 **한 벌 더 기록**된다.

```mermaid
flowchart TB
  subgraph same["같은 레이어"]
    S1[store 파일] <-->|하드링크| N1[node_modules 파일]
  end
  subgraph split["다른 레이어"]
    L1["COPY 레이어: store 1.2GB"]
    L2["RUN 레이어: 같은 데이터 1.2GB + 빌드 결과"]
    L1 --> L2
  end
  same -->|1벌 ≈ 1.3GB| R1[결과]
  split -->|2벌 ≈ 2.8GB| R2[결과]
```

store 레이어 크기는 그대로이고 app 쪽 용량만 늘어나지만, **그 늘어난 용량이 바로 중복분**이다. 같은 레이어였다면 app 쪽은 늘어나지 않았을 것이다.

## 오해하기 쉬운 점

| 오해 | 실제 |
|---|---|
| 심볼릭 링크가 깨져서 생긴 일이다 | pnpm의 심볼릭 링크(`node_modules/vue` → `.pnpm/...`)는 node_modules 안을 가리키므로 영향이 없다. 문제는 `.pnpm` 파일 ↔ store 사이의 **하드링크**다 |
| 같은 파일을 2번 세서 2배로 보이는 것이다 | 착시가 아니다. COPY 레이어 tar와 RUN 레이어 tar에 바이트가 **실제로 두 번** 들어 있다 |
| CONTENT SIZE만 늘고 DISK USAGE는 같다 | 레이어는 각각 따로 압축되어 레이어끼리 중복이 제거되지 않는다. **두 지표 모두** 늘어난다 |

## tar로 옮기면 왜 1벌로 돌아오는가?

store를 tar로 묶어 새 이미지로 가져와서 압축 해제와 install을 **한 RUN 안에서** 하면, 다시 1.3GB 근처로 돌아온다. 압축 덕분이 아니다. store와 node_modules가 같은 레이어에 생겨 하드링크가 유지되기 때문이다. 이미지 용량은 압축을 푼 상태로 계산된다.

| 방식 | store | node_modules | 결과 |
|---|---|---|---|
| `COPY --from` store → `RUN install/build` | COPY 레이어 | RUN 레이어 | 2벌 |
| `RUN tar -x && install && build` | 같은 RUN 레이어 | 같은 RUN 레이어 | 1벌 |

## store를 지워도 되는가?

**동작에는 문제가 없다.** 복사본이든 하드링크든, store 쪽 이름을 지워도 node_modules 쪽 이름이 남아 있으면 데이터는 유지된다. 단, global virtual store(`enableGlobalVirtualStore`)를 켜면 node_modules가 store를 심볼릭 링크로 가리키므로 이 경우는 깨진다.

**용량은 지우는 위치에 따라 다르다.** 레이어는 더하기만 되므로, 다른 RUN에서 지우면 "삭제됨" 표시(whiteout)만 추가되고 store는 앞 레이어에 그대로 남는다.

```dockerfile
RUN rm -rf /pnpm/store        # ❌ 별도 RUN: 용량 그대로

RUN ... && pnpm install --offline && pnpm build \
    && rm -rf /pnpm/store     # ✅ 같은 RUN: node_modules 1벌만 남음
```

## 결론: store는 빌드할 때만 쓰고 이미지에 남기지 않는다

| 방식 | store 위치 | 최종 이미지 |
|---|---|---|
| store COPY 후 RUN에서 빌드 | 이미지 레이어 | store + 복사본 (2벌) |
| 압축 해제·install·build·삭제를 한 RUN에서 | 같은 레이어 | node_modules 1벌 |
| bind/cache mount + `.output`만 복사 | 이미지 밖 | `.output`만 (수백 MB) |

```dockerfile
FROM pnpm-node-24:latest AS builder
WORKDIR /app/nuxt-app
COPY . .
RUN --mount=type=bind,from=frontend-deps,source=/pnpm/store,target=/tmp/store \
    cp -a /tmp/store /pnpm/store \
    && pnpm install --offline --frozen-lockfile && pnpm build

FROM node:24-slim AS runner
WORKDIR /app
COPY --from=builder /app/nuxt-app/.output ./.output
CMD ["node", ".output/server/index.mjs"]
```

Nuxt의 `.output`은 실행에 필요한 의존성을 직접 담고 있어서 runner 이미지에는 store도 node_modules도 필요 없다. 원칙은 하나다. **파일을 만든 RUN에서 정리까지 끝낸다.**

## 확인 방법

```bash
docker history <image>   # COPY 레이어와 RUN 레이어가 각각 큰지
docker run --rm <image> sh -c 'find /app/nuxt-app/node_modules/.pnpm -type f -links 1 | wc -l'
# 크면 별도 복사본, 0에 가까우면 store와 하드링크로 공유 중
```
