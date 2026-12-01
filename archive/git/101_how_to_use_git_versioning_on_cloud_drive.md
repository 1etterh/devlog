---
title: 클라우드 드라이브에서 git 버전 관리를 그대로 쓰는 방법
type: archive
tags: [archive, git, git_bundle, cloud_storage, icloud, multi_device_sync]
draft: true
---

**의문**: 클라우드 드라이브를 저장소로 쓰면서 git의 버전 관리를 그대로 활용하려면 어떻게 하는 게 좋은가?

드라이브에는 저장소를 두지 말고 **bundle 파일**을 둔다. bundle은 저장소 이력 전체를 파일 하나로 묶은 것이라, 드라이브가 잘하는 일(파일 하나를 통째로 동기화)과 맞는다.

저장소를 드라이브에 두면 수백 개 파일이 따로따로 동기화되다 중간 상태에서 깨진다. bundle은 파일이 하나라 "반만 올라간 저장소"가 생기지 않는다. 최악의 경우에도 충돌 사본이 하나 더 생길 뿐이고, 그 사본도 온전한 bundle이라 받아서 merge하면 된다.

## 쓰는 법

작업 리포는 각 기기 로컬에 두고, 드라이브에는 기기별 bundle만 올린다.

```bash
DRIVE="$HOME/Library/Mobile Documents/com~apple~CloudDocs/claude-shared"
ME=macbook   # 기기 이름

# 올리기 — 임시 파일로 만든 뒤 이름을 바꿔 덜 쓰인 파일이 동기화되지 않게 한다
git bundle create "$DRIVE/repo.$ME.bundle.tmp" --all \
  && mv "$DRIVE/repo.$ME.bundle.tmp" "$DRIVE/repo.$ME.bundle"

# 다른 기기에서 처음 받기
git clone "$DRIVE/repo.macbook.bundle" repo

# 이후 받기 — bundle을 remote로 등록해 두면 fetch가 된다
git remote add macbook "$DRIVE/repo.macbook.bundle"
git fetch macbook && git merge macbook/main
```

- **기기마다 자기 bundle에만 쓴다.** 기기별 폴더 격리와 같은 원리다. 같은 파일을 두 기기가 쓰는 일이 없어 드라이브 충돌이 구조적으로 생기지 않는다. 갈라진 이력은 git이 merge로 합친다.
- **bundle로는 push가 안 된다.** 올리기는 항상 `git bundle create`로 다시 만든다. commit 후 자동으로 돌리려면 `post-commit` 훅에 넣는다.
- **받기 전에 `git bundle verify <파일>`** 로 동기화가 끝난 온전한 파일인지 확인할 수 있다.
- 저장소가 커지면 매번 전체를 다시 올리게 된다. 설정·로그 같은 텍스트 저장소면 문제없는 크기다.

## 다른 방법과 비교

| 방법 | 드라이브에 올라가는 것 | 손상 위험 | 일상 사용 |
|---|---|---|---|
| **bundle (권장)** | 기기별 파일 하나 | 없음 | 명령 한 줄, 훅으로 자동화 가능 |
| bare repo를 드라이브에 | 저장소 내부 파일 전부 | 동시 push 때 있음 | 일반 `git push`/`fetch` 그대로 |
| 작업 리포를 드라이브에 | 작업 파일 + `.git` 전부 | 높음 | 쓰지 말 것 |
| rclone 계열 git remote 도우미 | 도구가 정한 형식 | 낮음 | 일반 `push`/`fetch`, 도구 설치·설정 필요 |
| 드라이브 자체 버전 기록 | 파일 그대로 | 없음 | git 아님 — 파일별 과거본만, 브랜치·diff·merge 없음 |

평소처럼 `git push`를 치는 편의가 꼭 필요하면 bare repo 방식에 안전 수칙(항상 보관 핀, 동시 push 피하기, 정기 `git fsck`)을 지키는 쪽이고, 손상 걱정 없이 쓰려면 bundle이다.

관련: [[013_can_cloud_storage_be_git_remote]], [[099_does_gitbutler_make_cloud_drive_git_storage_safe]]
