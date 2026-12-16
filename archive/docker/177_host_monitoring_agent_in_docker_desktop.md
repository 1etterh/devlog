---
title: Windows·macOS에서 호스트 모니터링 에이전트를 Docker로 띄우면 안 되는 이유
type: archive
tags: [archive, docker, docker_desktop, network_mode_host, wsl2, host_monitoring]
draft: true
---

## 질문

모니터링 에이전트(Java jar, 호스트의 CPU·메모리·디스크·네트워크 지표를 수집)를 실행하려면 Docker나 Java 중 하나만 있으면 되는가? Windows·macOS에서는?

## 답변 (실행 방식 비교)

네, 맞아요. 실행 방식이 두 가지라서 둘 중 하나만 깔려 있으면 됩니다.

| 실행 방식 | 필요한 것 | 근거 |
|---|---|---|
| **jar로 직접 실행** (`start.sh`) | **Java 17 이상** | `java -jar monitoring-agent.jar`로 실행해요. jar는 Spring Boot 3.2로 만들어졌고 `Build-Jdk-Spec: 17`이라 17 미만에서는 안 돌아갑니다. |
| **Docker로 실행** (docker-compose) | **Docker와 docker-compose** (호스트에 Java는 없어도 됨) | 에이전트 이미지 안에 OpenJDK 17이 들어 있어서 컨테이너 안의 Java로 jar를 실행합니다. |

Docker로 실행할 때 주의할 점이 있어요.
- **이미지가 `linux/amd64` 전용입니다.** ARM 서버나 Apple Silicon Mac에서는 에뮬레이션으로 돌아가서 느리거나 문제가 생길 수 있어요.
- **`network_mode: host`를 쓰기 때문에 Linux 호스트를 전제로 합니다.** Mac이나 Windows의 Docker Desktop에서 돌리면 실제 PC가 아니라 Docker VM의 CPU·메모리·네트워크 값을 수집하게 됩니다.
- **jar는 이미지에 들어 있지 않습니다.** compose 설정이 `/app/config/libs/monitoring-agent.jar`를 실행하므로 `config/libs/` 아래에 jar를 넣어 둬야 해요.

정리하면 Linux 서버에서는 둘 중 아무거나 써도 되고, Mac에서 테스트할 때는 jar와 Java로 실행하는 쪽이 맞습니다.

## 답변 (Windows는?)

Windows에서는 **Java 17 이상을 깔고 jar로 실행**해야 합니다. Docker는 쓸 수 없다고 보면 돼요.

### Docker를 쓸 수 없는 이유
Windows의 Docker Desktop은 Linux 컨테이너를 WSL2 가상 머신 안에서 실행합니다. 그래서 `network_mode: host`를 줘도 컨테이너가 보는 "호스트"는 Windows가 아니라 그 VM이에요. 에이전트는 오류 없이 돌아가지만 **Windows PC가 아니라 VM의 CPU·메모리·디스크·네트워크 값을 수집**하게 됩니다.

### jar로 실행할 때 바꿔야 할 것
에이전트는 OSHI(시스템 정보 수집 라이브러리, JNA 기반)로 지표를 모으고, OSHI는 Windows를 지원합니다. 다만 세 가지를 Windows에 맞게 바꿔야 해요.

1. **실행·종료 스크립트**
   - `start.sh`와 `stop.sh`는 bash, `nohup`, `pgrep`을 써서 Windows에서는 동작하지 않습니다.
   - 대신 아래처럼 실행하면 됩니다.
     ```bat
     java -jar monitoring-agent.jar
     ```
   - 창 없이 백그라운드로 돌리려면 `start javaw -jar monitoring-agent.jar`를 쓰세요.
   - 계속 켜 두는 용도라면 WinSW나 NSSM 같은 도구로 Windows 서비스에 등록하는 게 안정적입니다.

2. **`application.yml`의 `agent.disk-path`**
   - 지금 값은 `/`인데, Windows에서는 `C:\`처럼 드라이브로 적어야 합니다.

3. **`application.yml`의 `agent.network`**
   - 지금 값은 `em1`인데, 이건 Linux 인터페이스 이름입니다.
   - PowerShell에서 `Get-NetAdapter`로 실제 이름을 확인해 넣으세요.
   - OSHI가 인터페이스를 찾을 때 `Ethernet` 같은 표시 이름을 쓰는지, `eth0`·`ethernet_32768` 같은 내부 이름을 쓰는지는 코드를 확인하지 않아서 모릅니다. 실행해 보고 네트워크 값이 비어 있으면 다른 쪽 이름을 넣어 보세요.

### 정리
| OS | jar (Java 17+) | Docker |
|---|---|---|
| Linux (amd64) | ✅ | ✅ |
| macOS | ✅ | ⚠️ VM 지표 수집 |
| Windows | ✅ (스크립트·설정 수정 필요) | ⚠️ VM 지표 수집 |

아직 Windows에서 직접 실행해 보지는 않았어요. 위 내용은 jar의 라이브러리 구성과 설정 파일을 보고 판단한 것이라, 처음 띄운 뒤 디스크와 네트워크 값이 제대로 나오는지 로그(`agent.print: true`)로 확인해 보세요.

> **이후 정정**: 에이전트 코드를 확인해 보니 `disk-path`·`network`는 수집 대상을 걸러내지 않고 일치하는 항목을 목록 맨 앞에 둘 뿐이다. 두 값을 비워 두고 실행하면 선택 가능한 디스크·네트워크 목록을 출력하고 종료한다. 따라서 위의 "네트워크 값이 비어 있으면 다른 이름을 넣어 보라"는 안내는 틀렸고, 비워 두고 한 번 실행해 나온 이름을 적는 방식이 맞다.
