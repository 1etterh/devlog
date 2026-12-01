---
title: Windows용 git을 Linux에서 쓸 수 있는가
type: archive
tags: [archive, git, git_for_windows, linux, wsl, cross_platform]
draft: true
---

**의문**: Windows용 git을 Linux에서 사용할 수 있는가?

쓸 수는 있지만 쓸 이유가 없다. "Windows용 git"(Git for Windows)은 별도 제품이 아니라 같은 git 소스를 Windows에서 돌아가게 빌드한 것이라, Linux에서는 배포판의 git을 그대로 쓰면 된다.

- **실행 파일은 호환되지 않는다.** Git for Windows는 Windows 실행 파일(`.exe`)이라 Linux에서 바로 실행되지 않는다. Wine으로 억지로 돌릴 수는 있지만 경로·권한·줄바꿈 처리가 꼬여서 얻는 게 없다.
- **저장소는 완전히 호환된다.** `.git` 형식은 OS와 무관하다. Windows에서 만든 저장소를 Linux에서 clone하거나 복사해서 그대로 쓸 수 있고, 반대도 된다.
- **Git for Windows에 딸려 오는 것들은 Linux에 이미 있다.** Git Bash는 Windows에 bash와 유닉스 도구를 얹어 주려는 것이라 Linux에서는 필요 없다. 자격 증명 관리자(Git Credential Manager)는 Linux용도 따로 있다.

같은 저장소를 두 OS에서 오갈 때 실제로 걸리는 건 git 프로그램이 아니라 설정 차이다.

| 항목 | Windows | Linux | 증상 |
|---|---|---|---|
| 줄바꿈 | CRLF (`core.autocrlf=true`가 기본 설치 옵션) | LF | 파일 전체가 변경된 것으로 보임 → `.gitattributes`로 고정 |
| 실행 권한 | 없음 (`core.fileMode=false`) | 있음 | 권한만 바뀐 변경(`old mode 100644 / new mode 100755`)이 잡힘 |
| 대소문자 | 구분 안 함 | 구분함 | `File.txt`와 `file.txt`가 Windows에서 한 파일로 겹침 |
| 심볼릭 링크 | 기본으로는 텍스트 파일로 풀림 | 지원 | 링크가 깨진 채 체크아웃됨 |
| 파일명 | `:`·`?`·`CON` 등 금지, 경로 길이 제한 | 제한 거의 없음 | Linux에서 만든 파일이 Windows에서 체크아웃 실패 |

반대 방향은 흔히 쓴다. Windows에서 WSL을 켜고 그 안의 Linux git을 쓰는 방식이다. 다만 Windows 쪽 폴더(`/mnt/c/...`)의 작업 트리를 Windows git과 WSL git이 번갈아 건드리면 위 표의 줄바꿈·권한 차이가 그대로 나타나고 속도도 느리다. 한 작업 트리는 한쪽 git으로만 다루는 게 안전하다.
