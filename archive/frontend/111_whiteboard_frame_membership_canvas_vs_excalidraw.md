---
title: Obsidian Canvas 와 Excalidraw 는 프레임 소속을 어떻게 정하는가
type: archive
tags: [archive, whiteboard, frame_membership, excalidraw, json_canvas, diagram_editor]
draft: true
---

두 도구는 서로 반대 방식입니다. Obsidian Canvas는 소속을 저장하지 않고 위치로만 정하고, Excalidraw는 `frameId`를 저장하되 끌기와 크기 조절 때마다 위치로 다시 맞춥니다.

Excalidraw는 소스(`frame.ts`)를, Canvas는 파일 형식 스펙(JSON Canvas 1.0)을 확인했습니다. Canvas 앱의 실제 동작은 스펙에 없어서 아는 동작으로 적었고, 직접 확인한 것은 아닙니다.

| 경우 | Obsidian Canvas | Excalidraw |
| --- | --- | --- |
| 저장 | 소속 필드 없음. 그룹은 위치 · 크기 · 이름만 가짐 | 요소마다 `frameId` 저장 |
| 소속 기준 | 그룹 사각형 안에 있는가 (앱 동작, 미확인) | 걸치기만 해도 소속 |
| 프레임을 키울 때 | 안에 들어온 카드는 소속 (미확인) | 완전히 들어온 요소를 넣음 |
| 프레임을 줄일 때 | 밖으로 나간 카드는 빠짐 (미확인) | 더 이상 걸치지 않을 때 빠짐 |
| 여러 개를 함께 끌 때 | 카드마다 위치로 | 요소마다 판정, 그룹으로 묶인 것만 통째로 |
| 프레임을 옮겨 다른 요소 위에 놓을 때 | 다음에 그룹을 끌면 같이 움직임 (미확인) | 소속시키는 코드가 `frame.ts`에 없음 |
| 프레임 안의 프레임 | 됨 (위치로) | 안 됨 (코드에서 명시적으로 막음) |

## 근거

- JSON Canvas 1.0: `nodes` 배열은 평평하고, 노드 공통 필드는 `id` · `type` · `x` · `y` · `width` · `height` · `color` 뿐이다. 그룹 노드는 여기에 `label` · `background` · `backgroundStyle` 만 더한다. 스펙의 설명은 "Group type nodes are used as a visual container for nodes within it" 한 줄이고, "within"을 어떻게 정하는지는 적혀 있지 않다.
- Excalidraw `frame.ts`
  - 저장: `addElementsToFrame` 이 `frameId: frame.id` 를, `removeElementsFromFrame` 이 `frameId: null` 을 넣는다. 도형 검사는 이 값을 넣고 뺄 때만 쓴다.
  - 끌어 놓기: `elementOverlapsWithFrame` = 완전히 안 || 테두리와 교차 || 요소가 프레임을 품음.
  - 크기 조절: `getElementsInResizingFrame` — 완전히 들어온 요소(`getElementsCompletelyInFrame`)를 넣고, 기존 멤버는 더 이상 교차하지 않을 때(`isElementIntersectingFrame` 이 거짓) 뺀다. 넣는 기준과 빼는 기준이 다르다.
  - 그룹: 끌 때는 그룹 멤버 하나라도 걸치면 그룹 전체가 들어가고, 새 프레임을 만들거나 크기를 조절할 때는 그룹 전체가 들어와야 넣는다(`omitPartialGroups`).
  - 중첩: `addElementsToFrame` · `filterElementsEligibleAsFrameChildren` 이 프레임과 다른 프레임의 멤버를 건너뛴다("don't add frames or their children").

## 직접 만드는 편집 화면의 정의와 비교해서 눈에 띄는 점

- **둘 다 크기 조절로 소속이 바뀝니다.** "키워도 소속은 그대로", "줄이지 못하게 막기" 같은 규칙은 두 도구 어느 쪽에도 없습니다.
- **둘 다 여러 개 끌기를 하나씩 판정합니다.** "전체가 들어와야 소속"은 Excalidraw에서 그룹으로 묶인 요소에만 해당합니다.
- **소속 기준은 Excalidraw가 더 느슨합니다.** 걸치기만 해도 소속입니다.
- **깊이 제한 없는 중첩은 Canvas 쪽에 가깝습니다.** 프레임을 프레임 안에 넣는 것은 Excalidraw에서는 불가능합니다.

중첩을 허용하면서 소속을 따로 저장하면 두 값이 어긋나는 경우를 계속 규칙으로 메워야 하는데, Canvas는 저장하지 않아서 그 문제가 없습니다.
