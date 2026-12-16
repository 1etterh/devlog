---
title: macOS 로컬 네트워크 권한 목록에 같은 앱이 여러 개 보이는 이유
type: archive
tags: [archive, macos, local_network_permission, electron, code_signing]
draft: true
---

## 의문

응용 프로그램 폴더에는 VS Code가 하나뿐인데, 설정 → 개인정보 및 보안 → 로컬 네트워크 목록에는 왜 VS Code가 3개 있는가?

## 답

이 목록은 **설치된 앱 개수**를 보여 주지 않는다. **로컬 네트워크에 접근하려 한 실행 주체(프로세스) 하나마다** 항목이 하나씩 생긴다. VS Code는 앱 하나 안에 실행 파일 여러 개가 들어 있는 Electron 앱이다.

```
Visual Studio Code.app/Contents/Frameworks/
├── Code Helper.app            ← 일반 보조 프로세스
├── Code Helper (Plugin).app   ← 확장(extension host) — Remote, Live Server, 디버거 등
├── Code Helper (Renderer).app ← 화면(웹뷰) 렌더링
└── Code Helper (GPU).app
```

본체(`Visual Studio Code`)와 Helper들이 각각 로컬 네트워크(같은 LAN의 IP, mDNS·Bonjour 탐색 등)에 처음 접근할 때 macOS가 따로 권한을 묻고 따로 등록한다. 목록에서는 Helper가 상위 앱 이름·아이콘으로 표시되는 경우가 많아서 VS Code가 여러 개처럼 보인다.

### 개수가 늘어나는 다른 원인

| 원인 | 설명 |
|---|---|
| Helper 프로세스 | 위 설명 — 가장 흔한 원인 |
| 업데이트 · 재설치 | 서명·실행 경로가 바뀌면 macOS가 다른 앱으로 보고 새 항목을 만들고, 옛 항목은 남는다 |
| 다른 위치에서 실행한 적 있음 | 다운로드 폴더에서 바로 실행(App Translocation으로 임시 경로에서 실행됨), Insiders 판 등 |

## 정리

- 3개가 있어도 정상이다. 지우거나 막을 필요는 없다
- 하나만 끄면, 그 프로세스가 맡은 기능(예: 확장의 원격·로컬 서버 접속)만 같은 LAN에 못 닿는다
- 항목을 정리하고 싶으면 `tccutil`로는 지울 수 없다(로컬 네트워크 권한은 TCC DB가 아닌 별도 저장소에 있다). 다시 물어보게 하려면 보통 앱을 지우고 다시 설치하거나, 복구 모드에서 설정을 초기화해야 한다
