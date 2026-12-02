---
title: Docker 볼륨 마운트에서 Windows와 Linux의 경로 구분자 차이는 어떻게 해결되는가
type: archive
tags: [archive, docker, bind_mount, volume, path_separator, windows, wsl2]
draft: true
---

## 질문

Docker에 volume mount를 시켰을 때, Windows와 Linux의 파일 구분자가 서로 다른 것은 어떻게 해결하는가?

## 답변

해결할 것이 거의 없습니다. **구분자는 파일에 저장되는 것이 아니라 경로를 적는 표기법**이기 때문입니다.

- 파일시스템은 디렉터리마다 "이름 → 파일" 목록만 갖고 있습니다. `\`나 `/`는 디스크 어디에도 없고, OS에 경로를 말할 때만 쓰는 글자입니다.
- Windows의 Docker는 Linux 컨테이너를 **Linux VM(WSL2)** 안에서 돌립니다. Windows 폴더는 그 VM에 Linux 방식으로 마운트되고(`C:\Users\me` → `/mnt/c/Users/me` 같은 식), 컨테이너는 그것을 다시 마운트해서 봅니다.
- 그래서 컨테이너 안의 프로그램은 처음부터 끝까지 `/`만 봅니다. 변환은 마운트하는 순간 Docker Desktop이 한 번 해 주고 끝입니다.

구분자를 신경 써야 하는 곳은 **마운트 명령을 적는 한 줄**뿐입니다. 콜론 왼쪽은 호스트 표기, 오른쪽은 항상 Linux 표기입니다.

| 적는 곳 | 예 | 주의 |
|---|---|---|
| PowerShell | `-v ${PWD}:/app` | |
| cmd | `-v %cd%:/app` | |
| Git Bash | `-v "$(pwd)":/app` | `/app`을 `C:/Program Files/Git/app`으로 바꿔 버림 → `MSYS_NO_PATHCONV=1`을 앞에 붙이거나 `//app`으로 적음 |
| compose 파일 | `./data:/app/data` | 상대 경로 + `/`로 적으면 Windows·Linux 양쪽에서 그대로 동작 |
| named volume | `mydata:/app/data` | 호스트 경로가 아예 없음 (VM 안에 저장) |

구분자보다 실제로 문제를 일으키는 것은 이쪽입니다.

| 차이 | 증상 |
|---|---|
| 줄바꿈 (CRLF vs LF) | 셸 스크립트가 `bad interpreter: /bin/sh^M`으로 실패 |
| 대소문자 구분 | Windows 폴더는 `App.js`와 `app.js`를 같은 파일로 봄 → Linux 서버에 올리면 import가 깨짐 |
| 권한·소유자 | NTFS에는 Unix 권한 비트가 없어 전부 같은 권한으로 보이고 `chmod`가 남지 않음 |
| 파일 이름 | Windows는 `: * ? " < > \|`를 이름에 못 씀 → 컨테이너가 그런 이름의 파일을 만들면 실패 |
| 속도·파일 변경 감지 | Windows 폴더를 마운트하면 느리고, 변경 감지(inotify)가 안 올 수 있음 → 코드를 WSL2 파일시스템 안에 두면 해결 |

- 앱 코드에 경로를 하드코딩했을 때도, 컨테이너 안에서 도는 코드는 Linux에서 도는 것이므로 `/`가 맞습니다. Java `File.separator`, Node `path.join`은 실행 중인 OS 기준이라 컨테이너 안에서는 `/`를 돌려줍니다.
- Windows 컨테이너(Windows 커널로 도는 컨테이너)는 안에서도 `C:\`를 씁니다. 이때는 양쪽이 같은 표기라 역시 변환이 없습니다.
