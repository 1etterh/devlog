---
title: CSS Grid로 중첩 격자를 만들려면 template을 미리 다 지정해야 하나?
type: archive
tags: [archive, css_grid, subgrid, nested_grid, layout]
draft: true
---

## 질문

CSS Grid로 nested grid를 만들려면 미리 `grid-template-rows` / `grid-template-columns`를 지정하는 수밖에 없나? (예: 3×3 격자인데 첫 행이 다시 3:1 비율의 2행으로 나뉘는 경우)

## 답

반은 맞다. **비율(3:1)은 어딘가에 선언해야 한다**. Grid는 선언형이라 "알아서 3:1로 쪼개"는 없다. 다만 **어디에·어떻게 선언하느냐**는 선택지가 여러 개다.

### 1. 셀 안에서 다시 grid (진짜 nested)

바깥은 3×3만 알고, 첫 행 셀이 자기 안에서만 3:1을 선언한다.

```css
.outer { display: grid; grid-template: repeat(3, 1fr) / repeat(3, 1fr); }
.cell-split { display: grid; grid-template-rows: 3fr 1fr; }
```

바깥 template은 안쪽 분할을 몰라도 된다. 단점은 안쪽 행 경계가 바깥 다른 칸들과 정렬되지 않는다는 것(독립 grid).

### 2. 바깥 트랙을 더 잘게 + span (중첩 없이)

첫 행을 3:1로 쪼갠 효과를 바깥 트랙으로 표현한다. 다른 행 높이 = 4 단위로 맞추면 된다.

```css
.outer { grid-template-rows: 3fr 1fr 4fr 4fr; }
.a { grid-row: 1; }        /* 첫 행 위쪽 3 */
.b { grid-row: 2; }        /* 첫 행 아래쪽 1 */
.c { grid-row: 1 / 3; }    /* 첫 행을 나누지 않는 칸은 span */
```

모든 경계가 한 grid에 있어서 정렬은 완벽하지만, 분할이 늘수록 라인 계산이 복잡해진다.

### 3. `subgrid` (정렬이 필요한 nested)

자식이 부모 트랙을 물려받는다. 부모가 2번처럼 `3fr 1fr …`을 갖고, 첫 행 영역 자식이 `grid-row: 1 / 3; grid-template-rows: subgrid;`이면 안쪽 내용이 부모 라인에 그대로 정렬된다. 모든 주요 브라우저 지원(2023~).

### 4. 개수는 미리 안 정해도 됨 (implicit grid)

`grid-auto-rows: 1fr`, `grid-auto-flow`, `repeat(auto-fill, minmax(200px, 1fr))`처럼 **트랙 개수**는 자동 생성 가능. 하지만 **서로 다른 비율**은 결국 명시해야 한다.

### 5. 런타임에 동적으로 (사용자가 분할을 정하는 경우)

"미리 CSS에 박아야 한다"는 아니다. 레이아웃을 트리 데이터로 두고 재귀 컴포넌트가 각 노드마다 grid를 렌더하면서 template을 바인딩하면 된다.

```ts
type Node = { dir: 'rows' | 'cols'; sizes: number[]; children: (Node | Leaf)[] }
// :style="{ [dir === 'rows' ? 'gridTemplateRows' : 'gridTemplateColumns']: sizes.map(s => s + 'fr').join(' ') }"
```

대시보드 분할 편집기 같은 것이 이 방식(split pane 트리).

## 요약

| 방식 | 비율 선언 위치 | 다른 칸과 경계 정렬 | 적합한 경우 |
|---|---|:---:|---|
| 셀 안 nested grid | 그 셀 | ✗ | 분할이 국소적, 정렬 불필요 |
| 바깥 트랙 세분 + span | 바깥 grid | ✓ | 분할이 적고 고정 |
| subgrid | 바깥 grid (자식은 상속) | ✓ | 중첩 구조 + 정렬 필요 |
| implicit / auto | auto 규칙 | ✓ | 같은 크기 반복, 개수만 가변 |
| 데이터 → 재귀 + style 바인딩 | 런타임 데이터 | 구현 방식에 따라 | 사용자가 분할 편집 |
