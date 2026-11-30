---
title: Docker 이미지의 CONTENT SIZE와 DISK USAGE 차이
type: archive
tags: [archive, docker, containerd, image_store, disk_usage]
draft: true
---

## 어디서 보이는 값인가

containerd 이미지 스토어를 쓰는 최신 Docker(Docker Desktop 기본값)에서 `docker images`를 실행하면 아래처럼 두 크기가 따로 나온다.

```
IMAGE            ID             DISK USAGE   CONTENT SIZE   EXTRA
nginx:latest     4c1a1b...      240MB        72.9MB         U
```

## 한 줄 요약

| 항목 | 의미 | 기준 |
|---|---|---|
| **CONTENT SIZE** | 레지스트리에서 받은 이미지 콘텐츠(manifest·config·**압축된 레이어 blob**)의 크기 | 압축 상태, ≈ pull/push 전송량 |
| **DISK USAGE** | 이 이미지가 로컬 디스크에서 실제로 차지하는 크기 = 압축 blob + **압축 해제된 레이어(snapshot)** | 압축 + 비압축 합계 |

그래서 보통 **DISK USAGE > CONTENT SIZE**이고, 압축률이 좋은 이미지일수록 차이가 크다.

## 왜 두 값이 다른가 — 이미지를 두 번 저장하기 때문

```mermaid
flowchart LR
    R[(Registry)] -- pull: 압축 blob<br/>tar.gz / zstd --> CS[content store<br/>압축 blob 그대로 보관]
    CS -- unpack --> SN[snapshotter<br/>압축 해제된 파일시스템 레이어]
    SN -- 컨테이너 실행 시 사용 --> C[Container]

    CS -. CONTENT SIZE .- CS
    CS -. DISK USAGE = 둘의 합 .- SN
```

- **content store**: pull 받은 압축 레이어를 원본 그대로 보관한다. 다시 push하거나 다른 플랫폼으로 export할 때 digest가 그대로 유지되도록 하기 위함이다.
- **snapshotter (overlayfs 등)**: 컨테이너가 실제로 마운트할 수 있도록 레이어를 풀어둔 파일시스템이다.
- containerd 스토어는 이 둘을 **모두 유지**하므로, 디스크 사용량은 "압축본 + 해제본"이 된다.

## 기존(classic) 스토어와의 비교

| 구분 | classic 스토어 (overlay2 graphdriver) | containerd 이미지 스토어 |
|---|---|---|
| 압축 blob 보관 | ❌ pull 후 풀고 버림 | ✅ content store에 유지 |
| 압축 해제 레이어 | ✅ | ✅ |
| `docker images` 컬럼 | `SIZE` 하나 (비압축 크기) | `DISK USAGE` + `CONTENT SIZE` |
| 디스크 사용 | 상대적으로 적음 | 압축본만큼 더 씀 |
| 장점 | 공간 절약 | 멀티 플랫폼 이미지, attestation, 재push 시 digest 보존 |

즉 classic 스토어의 `SIZE`는 "압축 해제된 크기"였고, containerd 스토어에서는 그 값에 압축 blob까지 더한 것이 `DISK USAGE`다.

## 해석할 때 주의할 점

1. **공유 레이어는 이미지마다 중복 표시된다**
   같은 base 이미지를 쓰는 이미지들은 레이어를 공유하지만, `docker images`는 각 이미지에 그 크기를 모두 더해 보여준다. 전체 합계를 실제 사용량으로 보면 과대 계산이 된다. 실제 총량은 `docker system df`(공유분 중복 제거)로 확인한다.
2. **멀티 플랫폼 이미지**
   이미지 인덱스가 여러 플랫폼을 가리켜도, 로컬에 실제로 받은 플랫폼의 콘텐츠만 크기에 반영된다. `docker images --tree`로 플랫폼별 크기를 볼 수 있다.
3. **Docker Hub에 표시되는 크기 ≈ CONTENT SIZE**
   레지스트리 UI의 이미지 크기는 압축 크기이므로, 로컬 DISK USAGE와 다른 게 정상이다.
4. **컨테이너 쓰기 레이어는 별개**
   실행 중 컨테이너가 쓴 데이터(writable layer)는 이미지 크기가 아니라 `docker ps -s`의 SIZE로 따로 잡힌다.

## 정리

- **CONTENT SIZE = 네트워크로 주고받는 압축 크기**
- **DISK USAGE = 로컬에서 실제로 먹는 크기 (압축본 + 풀린 레이어)**
- 디스크 정리 판단은 `docker system df`, 전송량·레지스트리 비용 판단은 CONTENT SIZE를 본다.
