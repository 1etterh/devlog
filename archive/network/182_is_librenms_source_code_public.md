---
title: LibreNMS는 실제 소스까지 공개되어 있나
type: archive
tags: [archive, librenms, nms, open_source, gpl]
draft: true
---

아니요, **실제 소스가 전부 공개되어 있습니다.** 저장소가 나뉘어 있어서 Docker 쪽만 보면 설치 파일만 있는 것처럼 보입니다.

| 저장소 | 내용 | 라이선스 |
|---|---|---|
| [librenms/librenms](https://github.com/librenms/librenms) | **본체 소스**(PHP, Laravel). 웹 화면, 장비 발견, 폴링, 알림, DB 구조, MIB 파일, 테스트 | GPL |
| [librenms/docker](https://github.com/librenms/docker) | Docker 이미지를 만드는 파일만 | MIT |

Docker 이미지에도 비공개 프로그램이 들어 있지 않습니다. `Dockerfile`이 빌드할 때 공개된 본체 저장소를 `git clone`해서 설치합니다.

NMS를 만들 때 참고할 만한 위치는 다음과 같습니다.

| 경로 | 볼 것 |
|---|---|
| `LibreNMS/Modules/` | 수집 항목별 코드 |
| `LibreNMS/Modules/DiscoveryProtocols.php` | LLDP·CDP 등으로 이웃 장비를 찾는 부분 |
| `discovery.php`, `poller.php` | 장비 발견과 주기 수집의 시작점 |
| `mibs/` | 제조사별 MIB 파일 |
| `database/` | 테이블 구조 |

**주의:** GPL이라 동작 방식을 참고하는 것은 괜찮지만, 코드를 복사해 넣은 제품을 외부에 배포하면 그 제품의 소스도 GPL로 공개해야 할 수 있습니다. `mibs/`의 파일은 제조사마다 저작권 조건이 따로 있을 수 있습니다.
