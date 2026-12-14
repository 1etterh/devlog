---
title: docker ps의 CREATED와 STATUS(Up) 차이
type: archive
tags: [archive, docker, docker_ps, container_lifecycle]
draft: true
---

**5시간 전에 (재)시작돼서 지금까지 계속 켜져 있다는 뜻이다.**

| 칸 | 뜻 |
|---|---|
| `CREATED 12 days ago` | 컨테이너를 **만든** 시각 (`docker run`·`compose up`으로 생성). 재시작해도 안 바뀜 |
| `STATUS Up 5 hours` | **마지막으로 시작된 뒤 지금까지** 실행 중인 시간. 지금 살아 있다는 뜻 |

- 꺼진 컨테이너라면 `docker ps`에 아예 안 나오고, `docker ps -a`에서 `Exited (0) 3 days ago`처럼 보인다
- 세 컨테이너가 모두 똑같이 `Up 5 hours`인 건, 5시간 전에 **호스트 재부팅이나 Docker 데몬 재시작**이 있었고 restart 정책(`always`/`unless-stopped`)으로 같이 다시 올라왔을 가능성이 크다

확인하려면:

```bash
docker inspect -f '{{.State.StartedAt}} restart={{.RestartCount}}' <컨테이너>
uptime            # 호스트가 5시간 전에 부팅됐는지
```

`RestartCount`는 컨테이너가 스스로 죽어서 정책으로 재시작된 횟수라, 데몬·호스트 재시작으로 올라온 경우엔 0일 수 있다.
