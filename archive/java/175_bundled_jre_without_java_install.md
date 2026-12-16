---
title: JRE를 같이 넣으면 Java가 설치되지 않은 PC에서도 jar를 실행할 수 있나
type: archive
tags: [archive, java, jre, portable_runtime, jlink, deployment]
draft: true
---

**네, 됩니다.** JRE는 압축만 풀면 바로 쓸 수 있는 폴더라서 "설치"가 필수가 아닙니다. 그 폴더의 `bin/java`(Windows는 `bin\java.exe`)를 **경로로 직접 지정해 실행**하면, PC에 Java가 없어도 jar가 돌아갑니다.

### 폴더 구성 예시

```
monitoring-agent/
├── jre/                    ← JRE 17 압축 해제한 폴더 (bin/, lib/, conf/ ...)
├── monitoring-agent.jar
├── application.yml
└── start.sh / start.bat
```

```bash
# Linux / macOS
cd "$(dirname "$0")"
./jre/bin/java -jar monitoring-agent.jar
```

```bat
:: Windows
cd /d %~dp0
jre\bin\java.exe -jar monitoring-agent.jar
```

`java` 대신 `./jre/bin/java`를 쓰면 PATH나 JAVA_HOME과 무관하게 동작합니다.

### 주의점

| 항목 | 내용 |
|---|---|
| **OS·CPU별로 따로 필요** | JRE는 네이티브 실행 파일이라 Windows x64, Linux x64, Linux arm64, macOS arm64용이 각각 다릅니다. jar는 하나로 공통이지만 JRE는 배포 대상마다 맞는 걸 넣어야 합니다 |
| **버전** | jar가 Java 17로 빌드됐다면 17 이상 JRE |
| **용량** | 전체 JRE 약 40~50MB(압축), 풀면 약 130~200MB |
| **macOS 격리 속성** | 브라우저로 받은 JRE는 Gatekeeper에 막힐 수 있음 → `xattr -dr com.apple.quarantine jre` |
| **Linux 실행 권한** | 복사 중 권한이 빠지면 `chmod +x jre/bin/*` |
| **보안 업데이트** | 번들 JRE는 OS가 자동 업데이트하지 않으므로 직접 교체해야 합니다 |

### JRE 구하는 방법 / 대안 비교

| 방법 | 설명 | 용량 | 비고 |
|---|---|---|---|
| **배포판 JRE 압축본** | Adoptium Temurin 등에서 OS별 `.zip`/`.tar.gz` JRE 받아서 풀기 | 중간 | 가장 간단 |
| **jlink 커스텀 런타임** | JDK의 `jlink`로 필요한 모듈만 담은 최소 런타임 생성 | 작음 (수십 MB) | 필요한 모듈 누락 시 런타임 에러 → 검증 필요 |
| **jpackage** | jar + 런타임을 묶어 설치 파일(.msi/.exe/.deb/.pkg) 또는 실행 폴더 생성 | 중간 | 서비스 등록·아이콘 등 설치 경험까지 필요할 때 |
| **Docker 이미지** | 이미지 안에 JRE 포함 | 큼 | Linux 호스트 지표 수집에만 적합 |
| **GraalVM native-image** | Java 없이 도는 네이티브 실행 파일로 컴파일 | 작음 | Spring Boot·JNA 등 리플렉션/네이티브 라이브러리 설정이 까다로움 |

```bash
# jlink 예시 (JDK 17 필요). 필요한 모듈은 jdeps로 먼저 확인
jlink --add-modules java.base,java.logging,java.management,java.naming,java.net.http,java.sql,jdk.crypto.ec,jdk.unsupported \
      --strip-debug --no-header-files --no-man-pages --compress=2 \
      --output jre
```

> Spring Boot jar는 jdeps 분석이 잘 안 될 때가 많아서, 처음엔 **전체 JRE를 넣는 방식**이 안전합니다. 용량을 줄여야 할 때 jlink를 검토하세요.
