---
title: git squash 할 때 쓰는 rebase -i 는 무엇이고 reset --soft 와 무엇이 다른가
type: archive
tags: [archive, git, rebase, squash, reset_soft, rewrite_history]
draft: true
---

`git rebase -i`(interactive rebase)입니다. 커밋 여러 개를 골라 합치거나, 순서를 바꾸거나, 메시지를 고치는 명령입니다. 이번에 커밋을 합칠 때는 이 명령 대신 `git reset --soft`를 썼습니다. 결과는 같습니다.

## `git rebase -i`로 합치는 방법
```bash
git rebase -i HEAD~4          # 최근 4개 커밋을 편집
git rebase -i <기준 커밋>      # 이 커밋 "다음"부터 HEAD까지 편집
```
실행하면 편집기에 커밋 목록이 뜹니다(위가 오래된 것).
```
pick   aaaaaaa docs: ... 1
squash bbbbbbb docs: ... 2
squash ccccccc docs: ... 3
squash ddddddd docs: ... 4
```
- 첫 줄은 `pick`(남김)으로 두고, 합칠 커밋을 `squash`(`s`)나 `fixup`(`f`)으로 바꿔 저장합니다.
- 그러면 Git이 커밋을 하나씩 다시 적용하면서 바로 위 커밋에 합칩니다.
- `squash`는 메시지를 모아 편집할 수 있게 해 주고, `fixup`은 합쳐지는 쪽 메시지를 버립니다.

| 명령 | 뜻 |
|---|---|
| `pick` (`p`) | 그대로 둠 |
| `reword` (`r`) | 내용은 두고 메시지만 수정 |
| `edit` (`e`) | 그 커밋에서 멈춤 (내용 수정·분리용) |
| `squash` (`s`) | 위 커밋에 합치고 메시지도 합침 |
| `fixup` (`f`) | 위 커밋에 합치고 메시지는 버림 |
| `drop` (`d`) / 줄 삭제 | 커밋 제거 |
| 줄 순서 변경 | 커밋 순서 변경 |

## `reset --soft` 방식과의 비교
```bash
git reset --soft <기준 커밋>   # HEAD만 뒤로, 변경 내용은 스테이징에 남김
git commit -m "합친 메시지"
```

| | `rebase -i` | `reset --soft` + commit |
|---|---|---|
| 할 수 있는 것 | 일부만 합치기, 순서 바꾸기, 중간 커밋 수정·삭제 | 연속된 끝부분 커밋을 전부 하나로 |
| 진행 방식 | 커밋을 하나씩 다시 적용 (중간에 충돌이 날 수 있음) | 최종 결과를 한 번에 커밋 (충돌 없음) |
| 편집기 | 필요 (대화형) | 필요 없음 |

대화형 명령(`-i`)을 실행할 수 없는 환경이었고, 합칠 커밋 4개가 맨 끝에 연달아 있어서 `reset --soft`로 충분했습니다.

## 공통 주의점
- 둘 다 **이력을 새로 씁니다**. 커밋 id가 바뀝니다.
- 이미 push한 커밋을 합치면 `git push --force`가 필요합니다. 팀원이 그 커밋 위에서 작업 중이면 꼬입니다.
- 그래서 이미 push된 커밋은 빼고, push 안 된 커밋만 합쳤습니다.
- 실수했을 때는 `git reflog`에서 이전 HEAD를 찾아 `git reset --hard <id>`로 되돌릴 수 있습니다.
