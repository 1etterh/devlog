---
title: 구형 서버에서 쓰는 VS Code SFTP 방식 확장
type: archive
tags: [archive, vscode, sftp, ssh_fs, remote_development, ssh_key]
draft: true
---

있습니다. IntelliJ의 Browse Remote Host는 SFTP 방식이라 원격에 아무것도 설치하지 않는데, VS Code에도 같은 방식의 확장이 있습니다. 확장이 로컬에서만 돌기 때문에 서버의 glibc 버전과 무관합니다.

| 확장 | ID | 동작 | 맞는 용도 |
|---|---|---|---|
| **SFTP** | `Natizyskunk.sftp` | 원격 탐색기 + 로컬 사본, 저장 시 자동 업로드 | 코드 작업 (IntelliJ의 Deployment + Browse Remote Host와 가장 비슷) |
| **SSH FS** | `Kelvin.vscode-sshfs` | 원격 폴더를 작업 폴더로 바로 열기, 원격 터미널 제공 | 설정 파일·로그 열람과 간단한 수정 |

**추천은 SFTP 확장**입니다. 로컬에 사본이 있어서 검색, 자동완성, git이 평소처럼 동작합니다. SSH FS는 로컬 사본 없이 바로 열려 편하지만, 파일이 가상 파일시스템이라 전체 검색과 언어 기능이 느리거나 제한됩니다.

터미널은 확장 없이 VS Code 통합 터미널에서 `ssh <host>`를 쓰면 됩니다.

SFTP 확장 설정은 프로젝트의 `.vscode/sftp.json`에 둡니다. 명령 팔레트(`Cmd+Shift+P`, `Cmd+P`는 파일 검색)에서 `SFTP: Config`로 만듭니다.

```json
{
  "name": "<표시 이름>",
  "host": "<host>",
  "port": 22,
  "username": "<user>",
  "remotePath": "/원격/경로",
  "uploadOnSave": true
}
```

- **한계**: 원격에서 도는 디버거, 언어 서버, 원격 git 연동은 Remote-SSH만 가능합니다. 두 확장은 파일 편집과 전송까지만 됩니다.
- **유지 상태**: 두 확장의 최근 업데이트 여부는 설치 전에 마켓플레이스에서 확인합니다.

## 연결 해제

"연결 끊기" 명령은 따로 없는 것으로 기억합니다(미확인). 연결은 탐색·업로드할 때 열리고 유휴 상태로 남아 있다가 창을 닫으면 끊깁니다.

| 목적 | 방법 |
|---|---|
| 지금 연결만 끊기 | `Developer: Reload Window`, 또는 창 닫기 |
| 저장 시 자동 업로드만 멈추기 | `sftp.json`에서 `"uploadOnSave": false` |
| 이 프로젝트에서 완전히 끄기 | `sftp.json` 삭제, 또는 확장을 `Disable (Workspace)` |
| 진행 중인 전송만 취소 | `SFTP: Cancel All Transfers` |

## 비밀번호 저장

`sftp.json`에 `"password": "..."`를 넣으면 다시 묻지 않습니다. 다만 **평문 그대로** 파일에 남고, 암호화해서 저장하는 기능은 없습니다.

그래서 **SSH 키 등록**을 권합니다. 비밀번호를 한 번만 입력하면 이후 터미널 `ssh`와 SFTP 확장 모두 입력 없이 접속됩니다.

1. 키를 서버에 등록합니다(이때 비밀번호 한 번 입력).
   ```bash
   ssh-copy-id -i ~/.ssh/id_ed25519.pub <host>
   ```
2. `ssh <host>`가 비밀번호 없이 들어가지는지 확인합니다.
3. `sftp.json`에 키 경로를 추가합니다.
   ```json
   "privateKeyPath": "~/.ssh/id_ed25519"
   ```

키에 암호(passphrase)를 걸어 두었다면 `"passphrase": true`를 추가해야 접속 때 물어보는 것으로 기억합니다(미확인).

키 등록이 안 되는 서버라 `password` 평문 저장을 쓴다면, `sftp.json`이 git에 올라가지 않도록 ignore 대상에 넣어 둡니다.
