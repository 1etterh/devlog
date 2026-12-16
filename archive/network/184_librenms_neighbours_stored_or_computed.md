---
title: LibreNMS의 이웃(Neighbours)은 DB에 저장되나, 그때그때 계산하나
type: archive
tags: [archive, librenms, nms, lldp, cdp, topology]
draft: true
---

**DB에 저장됩니다.** `links` 테이블에 들어가고, 화면은 장비에 다시 묻지 않고 이 테이블을 읽습니다.

## 흐름

```mermaid
flowchart LR
  D[장비의 LLDP · CDP 표] -->|장비 발견, 기본 6시간마다| L[(links 테이블)]
  L --> N[Neighbours 탭]
  L --> M[네트워크 맵]
```

- **5분마다 도는 수집(polling)에서는 갱신하지 않습니다.** 이웃은 장비 발견(discovery) 때만 읽습니다.
- 발견할 때마다 장비의 최신 이웃 목록과 `links`를 비교해 새것은 넣고 **사라진 것은 지웁니다.** 그래서 테이블에는 마지막 발견 시점의 모습만 있고 과거 연결 이력은 없습니다.
- 케이블을 바꿔도 다음 발견 전까지는 옛 연결이 보입니다. 바로 갱신하려면 발견을 직접 실행합니다(`lnms device:discover 장비ID -m discovery-protocols`).

## links 테이블

| 컬럼 | 뜻 |
|---|---|
| `local_device_id`, `local_port_id` | 이웃을 알려 준 장비와 포트 |
| `protocol` | 찾은 방법(`lldp`, `cdp` 등) |
| `remote_hostname`, `remote_port` | 이웃이 알려 준 이름과 포트(문자열) |
| `remote_device_id`, `remote_port_id` | 이웃이 등록된 장비면 그 ID. 등록 안 된 장비면 `0`과 `NULL` |

- 등록하지 않은 이웃도 이름과 포트 문자열로 저장합니다.
- 한 줄은 **한 장비가 본 방향**입니다. 양쪽 장비를 다 등록하면 같은 케이블이 두 줄(A→B, B→A)이 될 수 있습니다.
- 같은 이웃을 LLDP와 CDP로 모두 찾으면 프로토콜별로 따로 저장합니다.
