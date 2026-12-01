---
title: GitButler를 쓰면 클라우드 드라이브를 git 저장소로 써도 되는가
type: archive
tags: [archive, git, gitbutler, icloud, cloud_storage, multi_device_sync]
draft: true
---

**의문**: 여러 PC에서 Claude 설정을 공유할 때, GitButler를 쓰면 iCloud를 git 저장소로 써도 괜찮아지는가?

GitButler를 써도 iCloud를 git 저장소로 쓰는 건 여전히 무리다. GitButler는 git 위에서 도는 클라이언트일 뿐이라, 파일별 비동기 동기화 vs `.git`의 일관성이라는 위험을 하나도 바꾸지 못한다.

- **저장 방식이 그대로다.** 객체·refs·pack 파일을 같은 `.git`에 쓴다. iCloud가 그중 일부만 먼저 올리거나 pack을 내려버리면 깨지는 건 어떤 클라이언트를 쓰든 같다.
- **작업 리포를 iCloud에 두면 오히려 더 위험하다.** GitButler는 가상 브랜치 상태(`.git/gitbutler/`), 작업 기록 스냅샷, `gitbutler/workspace` 브랜치를 수시로 갱신한다. 일반 git보다 `.git`에 쓰는 횟수가 많아 동기화 도중에 걸릴 창이 넓어진다.
- **가상 브랜치 상태는 기기 간에 공유되지 않는다.** 프로젝트 등록 정보가 기기별 앱 데이터에 있어서, iCloud로 `.git`을 맞춰도 다른 PC에서 그대로 이어지지 않는다.
- **bare repo만 iCloud에 두는 변형도 위험도는 같다.** 두 기기가 각자 push하면 refs 파일이 충돌 사본으로 갈라지는 문제는 그대로다. GitButler가 로컬 경로 remote를 문제없이 다루는지는 확인하지 못했다.
- **append 로그에는 이점이 없다.** GitButler의 장점은 여러 브랜치를 동시에 작업하는 것인데, 매일 append만 하는 Q&A 로그에는 해당 사항이 없다.

순수 iCloud + 기기별 폴더 격리 방식을 유지하는 게 맞다. git 이력이 필요해지면 GitButler를 쓰더라도 원격은 GitHub private 같은 실제 git 서버로 두고, iCloud는 저장소 역할에서 뺀다.

관련: [[013_can_cloud_storage_be_git_remote]]
