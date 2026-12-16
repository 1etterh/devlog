---
title: docker-compose의 hostname은 무엇인가
type: archive
tags: [archive, docker, hostname, docker_compose, etc_hosts]
draft: true
---

## hostname이란

**hostname은 컴퓨터(또는 컨테이너)가 스스로를 부르는 이름**입니다. 터미널에서 `hostname`을 치면 나오는 값이고, 리눅스에서는 `/etc/hostname`에 저장됩니다.

docker-compose의 `hostname: sv196`은 "이 컨테이너 안에서 `hostname`을 치면 `sv196`이 나오게 하라"는 설정입니다.

```bash
docker exec 컨테이너 hostname   # → sv196
```

## 왜 지정했을까

에이전트가 수집한 정보를 서버에 보낼 때 **"어느 서버의 데이터인지"를 구분하는 이름**으로 hostname을 쓰는 경우가 많습니다. 컨테이너 hostname을 따로 정하지 않으면 Docker가 `a1b2c3d4e5f6` 같은 컨테이너 ID를 hostname으로 넣어 줍니다. 그래서 실제 서버 이름(`sv196`)과 같게 맞춰 둔 것입니다.

## 이름(hostname) ≠ 주소(IP)

에러가 난 이유는 **이름이 있다고 그 이름의 주소를 아는 것은 아니기 때문**입니다.

| 구분 | 역할 | 저장 위치 |
|---|---|---|
| hostname | 내 이름 | `/etc/hostname` |
| 이름 → IP 매핑 | 그 이름이 어느 IP인지 | `/etc/hosts`, DNS |

`InetAddress.getLocalHost()`는 ① 내 이름(`sv196`)을 읽고 ② 그 이름의 IP를 `/etc/hosts`나 DNS에서 찾습니다. ①은 성공했지만 ②에서 `sv196` 항목이 없어 `UnknownHostException`이 났습니다.

## 네트워크 모드별 동작

| 설정 | `/etc/hosts`에 hostname 자동 등록 |
|---|---|
| 기본(bridge) 네트워크 + `hostname` | O (컨테이너 IP로 등록됨) |
| `network_mode: host` + `hostname` | X (호스트의 hosts 파일을 그대로 씀) |

그래서 `extra_hosts: "sv196:127.0.0.1"`로 이름 → IP 매핑을 직접 넣어 준 것입니다.
