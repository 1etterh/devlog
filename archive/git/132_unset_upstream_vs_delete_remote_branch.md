---
title: 로컬 브랜치의 upstream 연결 끊기 vs 원격 브랜치 삭제
type: archive
tags: [archive, git, upstream, remote_branch, prune]
draft: true
---

질문이 두 가지로 읽힐 수 있어 둘 다 적습니다.

## 1. 로컬 브랜치와 upstream의 연결만 끊기 (원격 브랜치는 그대로)
```bash
git branch --unset-upstream            # 지금 브랜치
git branch --unset-upstream <브랜치>    # 다른 브랜치
```
- `.git/config`의 `branch.<이름>.remote`·`merge` 설정만 지웁니다.
- 이후 `git status`에 "ahead/behind"가 안 나오고, 인자 없는 `git pull`/`git push`는 대상을 몰라 실패합니다.
- 다시 연결: `git branch -u origin/<브랜치>` (또는 `git push -u origin <브랜치>`)

## 2. upstream인 원격 브랜치 자체를 지우기
```bash
git push origin --delete <브랜치>       # 원격 저장소에서 삭제
git push origin :<브랜치>               # 옛 문법, 같은 동작
```
- 원격 서버(Bitbucket 등)에서 브랜치가 사라집니다. 같은 브랜치를 쓰는 다른 사람에게도 영향이 갑니다. 되돌리려면 그 커밋을 다시 push해야 합니다.
- 내 로컬 브랜치는 남습니다. 연결 대상이 사라져 `git status`에 `[gone]`으로 표시됩니다.

## 함께 쓰는 정리 명령
| 명령 | 하는 일 |
|---|---|
| `git fetch --prune` (`-p`) | 원격에서 이미 지워진 브랜치의 로컬 추적 참조(`origin/<브랜치>`)를 정리 |
| `git branch -dr origin/<브랜치>` | 로컬에 남은 원격 추적 참조 하나만 삭제 (원격 서버는 그대로) |
| `git branch -vv` | 브랜치별 upstream과 `[gone]` 여부 확인 |
| `git branch -d <브랜치>` / `-D` | 로컬 브랜치 삭제 (`-D`는 머지 안 돼도 강제) |

연결만 끊으려는 거면 1번, 서버의 브랜치까지 없애려는 거면 2번입니다. 2번은 공유 브랜치에 쓰면 팀원에게 영향이 갑니다.
