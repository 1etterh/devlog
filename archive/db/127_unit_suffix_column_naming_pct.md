---
title: cpu_pct 의 pct 는 뭔가 — 단위 접미사 열 이름 규칙
type: archive
tags: [archive, column_naming, unit_suffix, decimal]
draft: true
---

**pct = percent(퍼센트)의 줄임말**이다. `cpu_pct`는 "CPU 사용률(%)"이다.

## 값의 모양
- **0~100 사이 숫자**다. 0~1 비율이 아니라서 45%면 `0.45`가 아니라 `45.00`으로 저장된다.
- DB 타입은 `DECIMAL(5,2)`라 소수 둘째 자리까지 담는다(최대 `999.99`).
- 수집기의 퍼센트 계산 함수가 `사용량 × 100 / 전체`로 계산하고, 결과를 **0~100 안으로 자른다.** 코드 주석에 이유가 있다. 장비가 이상한 값을 주면 `DECIMAL(5,2)` 범위를 넘고, 그러면 그 주기의 반영 전체가 롤백되기 때문이다.
- 값마다 계산하는 법이 다르다.
  - CPU: 코어별 부하(`hrProcessorLoad`)의 평균
  - 메모리·디스크: 사용량 ÷ 전체 용량

## 같은 방식으로 지은 이름들
이 스키마는 **열 이름 끝에 단위를 붙이는** 규칙을 쓴다.

| 접미사 | 뜻 | 예 |
|---|---|---|
| `_pct` | 퍼센트 (0~100) | `cpu_pct`, `mem_pct`, `disk_pct` |
| `_bps` | bits per second (초당 비트) | `rx_bps`, `tx_bps` |
| `_mbps` | 초당 메가비트 | `speed_mbps` |
| `_dt` | 날짜·시각 | `last_seen_dt`, `status_chg_dt` |
| `_cnt` | 횟수 | `fail_cnt` |
| `_cd` | 코드 값 | `status_cd` |

이렇게 하면 이름만 봐도 단위를 알 수 있다. 화면에서 `%`나 `Mbps`를 붙일 때 단위를 잘못 붙이거나, 0.45를 45%로 착각하는 실수를 막아 준다. 응답 필드도 같은 이름을 써서 `cpuPct`·`rxBps`·`speedMbps`다.
