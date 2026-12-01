---
title: PuTTY는 붙는데 왜 VS Code Remote-SSH만 안 되는가
type: question
tags: [question, vscode, remote_ssh, glibc, ssh, linux]
draft: true
---

## 의문

내부망의 오래된 Linux 서버에 VS Code Remote-SSH로 접속했더니 이런 에러가 났다.

```
Could not establish connection to "<host>": The remote host does not meet the prerequisites for running VS Code Server.
```

같은 서버에 PuTTY나 터미널 `ssh`로는 문제없이 들어간다. 그러면 서버 쪽에 **VS Code만 막는 설정**이 있는 걸까?

## 답

막는 설정은 없다. 서버는 누가 접속했는지 구분하지 않는다. 차이는 **접속한 뒤에 원격 서버에서 무엇을 실행하느냐**에 있다.

- PuTTY·`ssh`: 서버에 이미 있는 `sshd`와 셸만 쓴다. 원격에 새로 설치하는 것이 없다.
- VS Code Remote-SSH: SSH로 들어간 뒤 원격 서버에 **VS Code Server**(Node.js 기반 프로그램)를 내려받아 실행한다. 파일 탐색, 확장, 언어 서버, 터미널이 전부 이 서버 프로그램 위에서 돈다.

VS Code Server는 미리 빌드된 바이너리라서 특정 버전 이상의 시스템 라이브러리가 있어야 실행된다. 그래서 설치 스크립트가 먼저 요구 사항을 검사하고, 미달이면 실행을 시도하지 않고 위 에러를 낸다. 에러 문구가 "접속 불가"처럼 보이지만 실제로는 **SSH 접속은 성공했고 서버 프로그램 실행 조건이 안 맞은 것**이다.

```mermaid
sequenceDiagram
    participant C as 클라이언트
    participant S as 원격 서버

    Note over C,S: PuTTY · ssh
    C->>S: SSH 접속
    S-->>C: 셸 (끝)

    Note over C,S: VS Code Remote-SSH
    C->>S: SSH 접속 (여기까지는 동일)
    C->>S: 설치 스크립트 실행
    S->>S: glibc · libstdc++ · 아키텍처 검사
    alt 요구 사항 충족
        S->>S: VS Code Server 내려받아 실행
        S-->>C: 포트 포워딩으로 연결
    else 미달
        S-->>C: prerequisites 에러
    end
```

## 접속 방식별로 원격 서버에 필요한 것

| 방식 | 원격에서 실행되는 것 | 원격 서버 요구 사항 |
|---|---|---|
| PuTTY · `ssh` | 기존 `sshd` + 셸 | 사실상 없음 |
| `scp` · SFTP 클라이언트 | `sshd`의 sftp 서브시스템 | 사실상 없음 |
| SSHFS 마운트 | sftp 서브시스템 | 사실상 없음 (편집기는 로컬에서 동작) |
| VS Code Remote-SSH | VS Code Server (Node.js) | glibc · libstdc++ 최소 버전, 지원 아키텍처 |
| JetBrains 원격 개발 | IDE 백엔드 (JVM) | 지원 OS · 메모리 등 별도 요구 사항 |

원격에 자기 프로그램을 설치하는 도구일수록 서버 환경을 탄다.

## VS Code Server 요구 사항 (1.99 이후)

| 항목 | 최소 | 확인 명령 |
|---|---|---|
| glibc | 2.28 | `ldd --version` |
| libstdc++ | 3.4.25 | `strings /usr/lib64/libstdc++.so.6 \| grep GLIBCXX` |
| 아키텍처 | x86_64 · arm64 · armhf | `uname -m` |
| 커널 | 4.18 | `uname -r` |

| 배포판 | glibc | 가능 여부 |
|---|---|---|
| CentOS / RHEL 7 | 2.17 | 불가 |
| Ubuntu 18.04 | 2.27 | 불가 |
| RHEL 8 계열 | 2.28 | 가능 |
| Ubuntu 20.04 이상 | 2.31 이상 | 가능 |

glibc는 OS의 거의 모든 프로그램이 의존하는 라이브러리라 단독으로 올리기 어렵다. 그래서 실질적인 선택지는 다음 정도다.

- OS 업그레이드
- 요구 사항을 만족하는 다른 서버에 Remote-SSH로 붙고, 그 안의 터미널에서 구형 서버로 `ssh`
- 별도 경로에 새 glibc(sysroot)를 두고 `patchelf`로 연결하는 우회 (공식 문서에 있으나 지원 대상은 아님)
- 구형 서버는 터미널 `ssh`나 SSHFS로만 다루기

## 정리

"SSH 클라이언트는 되는데 VS Code만 안 된다"는 접근 제어 문제가 아니라, VS Code가 **SSH 클라이언트가 아니라 원격에 서버 프로그램을 설치해 쓰는 도구**이기 때문에 생기는 차이다. 서버의 `ldd --version`부터 확인하면 된다.
