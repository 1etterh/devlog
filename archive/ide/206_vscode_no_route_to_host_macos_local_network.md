---
title: macOS에서 VSCode에서만 No route to host가 나는 이유
type: archive
tags: [archive, macos, local_network_privacy, vscode, ehostunreach]
draft: true
---

거의 확실히 **macOS 15(Sequoia)의 "로컬 네트워크" 권한** 문제다. 백엔드가 사설 IP(192.168.x.x)이기 때문이다.

## 왜 VSCode만?

- macOS 15부터 **앱별로** 로컬 네트워크(사설 IP 대역) 접근 권한을 따로 받는다.
- 권한이 없는 앱이 `192.168.x.x`로 연결하면 커널이 막고, 에러는 하필 `EHOSTUNREACH` = **No route to host**로 나온다. 라우팅 문제처럼 보여서 헷갈린다.
- VSCode 통합 터미널에서 띄운 `pnpm dev`, `curl`, node 프로세스는 **VSCode의 권한을 물려받는다**.
- 그래서 iTerm·터미널.app(허용됨)에서는 되고, VSCode(미허용 또는 팝업을 놓침)에서만 안 된다.

| 실행 위치 | 권한 주체 | 결과 |
|---|---|---|
| 터미널.app / iTerm | 터미널 앱 | 허용돼 있으면 정상 |
| VSCode 통합 터미널 | Visual Studio Code | 미허용이면 No route to host |
| 브라우저 → localhost 프록시 | 브라우저는 localhost만 접근, 사설 IP 접근은 node 서버 | node를 띄운 앱의 권한을 따름 |

`localhost`·`127.0.0.1`·공인 IP는 이 권한과 무관하다. 사설 대역(192.168/16, 10/8, 172.16/12)과 mDNS 접근만 해당한다.

## 해결

1. **시스템 설정 → 개인정보 보호 및 보안 → 로컬 네트워크** → `Visual Studio Code` 켜기
2. VSCode **완전 종료(⌘Q)** 후 다시 실행 — 이미 떠 있는 프로세스엔 바로 반영되지 않는다
3. 목록에 VSCode가 없거나, 켜져 있는데도 안 되면 권한 상태가 꼬인 경우다 (VSCode 업데이트 뒤 서명이 바뀌어 자주 생김). 끄고 켜기를 한 번 하거나, VSCode 재설치 후 첫 접속 때 뜨는 허용 팝업에서 "허용"
4. Cursor·Windsurf 같은 VSCode 계열 에디터도 앱마다 따로 켜야 한다

## 확인 방법

VSCode 터미널과 터미널.app에서 같은 명령을 돌려 비교한다.

```bash
curl -k -m 3 https://192.168.0.x:포트/
```

VSCode 쪽만 `No route to host`면 이 문제가 맞다.
