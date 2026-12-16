---
title: Docker 이미지를 받으려면 로그인해야 하는가
type: archive
tags: [archive, docker, docker_hub, airgapped, rate_limit]
draft: true
---

공개 이미지는 로그인 없이 받을 수 있다. LibreNMS 설치에 쓰는 `librenms/librenms`, `mariadb`, `redis` 는 모두 Docker Hub 의 공개 이미지다.

필요한 것은 로그인이 아니라 서버가 인터넷(Docker Hub)에 나갈 수 있는지다.

| 서버 상황 | 방법 | 로그인 |
|---|---|---|
| 인터넷 됨 | 서버에서 바로 받음 | 필요 없음 |
| 인터넷 안 됨 | 인터넷 되는 PC 에서 `docker save` 로 묶어 옮기고 서버에서 `docker load` | 필요 없음 |

로그인이 필요한 경우:

- 비공개 이미지를 받을 때
- 이미지를 올릴 때(`docker push`)
- 받기 횟수 제한에 걸렸을 때 — 로그인하지 않으면 공인 IP 기준으로 횟수를 센다. 같은 공인 IP 를 쓰는 사람이 많으면 `toomanyrequests` 가 날 수 있고, 이때 무료 계정으로 `docker login` 하면 계정 기준으로 따로 센다

서버에서 확인: `docker pull redis:7.2-alpine` 이 되면 그대로 설치하면 된다.
