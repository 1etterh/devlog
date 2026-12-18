---
title: VS Code 확장(DB·SSH·SFTP)이 IntelliJ 플러그인보다 자주 실패하는 이유
type: archive
tags: [archive, vscode, intellij, ide_extension, remote_ssh, sftp]
draft: true
---

설치 자체가 아니라 **확장이 처음 실행될 때 바깥 것을 더 받아 오거나 더 띄워야 해서** 실패하는 경우가 대부분입니다. 두 IDE의 플러그인 구조가 다릅니다.

## 구조 차이

| 구분 | IntelliJ 플러그인 | VS Code 확장 |
|---|---|---|
| 실행 위치 | IDE와 같은 JVM 프로세스 안 | 별도 Node.js 프로세스(Extension Host) |
| 기능 구현 | Java 라이브러리를 jar로 묶어 배포 (JDBC·SSH·SFTP 모두 Java 구현) | 확장은 껍데기, 실제 일은 **따로 받는 바이너리·npm 모듈·원격 서버**가 하는 경우가 많음 |
| DB | Database Tools가 JDBC 드라이버 사용 (jar 하나, 직접 지정 가능) | SQLTools 등은 드라이버가 별도 확장이고, 첫 실행 때 **npm으로 node 모듈 설치** |
| SSH | 로컬에서 SSH 연결만 하면 끝 | Remote-SSH는 **원격 서버에 VS Code Server를 설치**해서 그 위에서 확장을 돌림 |
| 품질 관리 | JetBrains가 번들(유료판 공식 기능) | 대부분 개인·커뮤니티 확장 |

IntelliJ는 "이미 다 들어 있는 기능"이고, VS Code는 "연결할 때 필요한 것을 그때 깔아서 맞추는 구조"라 환경에 따라 깨지는 지점이 많습니다.

## 자주 깨지는 지점

### Remote-SSH
- **원격에 인터넷이 없음** → VS Code Server 다운로드 실패 (폐쇄망에서 가장 흔함). `remote.SSH.localServerDownload` 설정으로 로컬에서 받아 올리거나, 서버 tar를 `~/.vscode-server/cli/servers/Stable-{commit}/server/`에 직접 풀어 둬야 함 — commit 해시가 로컬 VS Code 버전과 **정확히** 같아야 함
- **원격 OS가 오래됨** → VS Code 1.86부터 glibc 2.28 이상 요구. CentOS 7 / RHEL 7 같은 오래된 서버는 서버 설치 후 실행 실패
- 원격 `~/.bashrc`가 무언가를 출력(`echo`)하면 핸드셰이크가 깨짐
- sshd의 `AllowTcpForwarding no` → 포트 포워딩으로 붙는 구조라 연결 실패
- 홈 디스크 부족, `/tmp` noexec

### SFTP 확장
- 원본 확장(liximomo)은 오래 방치됨 → 포크(Natizyskunk) 사용 권장
- Node의 ssh2 라이브러리 구현이라 **서버의 오래된 알고리즘(ssh-rsa, 옛 KEX)** 이나 OpenSSH 새 키 형식과 안 맞으면 인증 실패 (IntelliJ도 겪지만 VS Code 쪽이 덜 다듬어짐)
- `.vscode/sftp.json` 설정을 직접 써야 하고, 오타가 나도 에러가 불친절함

### DB 확장
- 드라이버가 npm 모듈이라 **인터넷·npm 없으면 설치 실패**
- Oracle·SQLite처럼 **네이티브 모듈**이 필요한 드라이버는 OS·CPU·Node 버전에 맞는 빌드가 없으면 실패
- Remote-SSH 상태면 확장이 **원격 쪽에서** 돌아서 원격 서버에도 같은 조건이 필요함

### 공통
- 확장의 `engines.vscode`가 지금 VS Code 버전보다 높으면 설치 거부
- VS Code 파생 에디터(Cursor, VSCodium 등)는 MS 마켓플레이스 대신 Open VSX를 쓰고, **Remote-SSH 같은 MS 독점 확장은 라이선스상 공식 지원 대상이 아님**
- 확장이 "로컬용(UI)"인지 "작업 공간용(원격)"인지에 따라 설치되는 위치가 달라 헷갈림

## 정리

```mermaid
flowchart LR
  A[확장 설치] --> B[첫 실행]
  B --> C{외부 것이 필요?}
  C -->|드라이버 npm| D[인터넷·npm·네이티브 빌드]
  C -->|Remote-SSH| E[원격에 서버 설치<br/>glibc·인터넷·sshd 설정]
  C -->|SFTP| F[ssh2 라이브러리<br/>알고리즘·키 형식]
  D & E & F --> G[여기서 대부분 실패]
```

IntelliJ는 필요한 것이 jar로 이미 들어 있어 "설치 = 동작"이고, VS Code는 "설치 후 실행 때 환경을 한 번 더 맞춰야" 해서 폐쇄망·오래된 서버에서 특히 잘 깨집니다. 어떤 확장에서 어떤 에러 문구가 나오는지 알려 주면 그 지점을 짚어 볼 수 있습니다.
