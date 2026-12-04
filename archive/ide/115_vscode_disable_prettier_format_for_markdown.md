---
title: VS Code에서 마크다운만 Prettier 자동 포매팅 끄기
type: archive
tags: [archive, vscode, prettier, markdown, format_on_save]
draft: true
---

사용자 설정(`settings.json`)에 전역으로 `editor.formatOnSave`, `editor.formatOnPaste`, `editor.formatOnType`이 전부 `true`이고 기본 포매터가 Prettier라서, 마크다운도 저장·붙여넣기·입력할 때마다 포매팅된다.

마크다운만 끄려면 `Cmd+Shift+P` → "Preferences: Open User Settings (JSON)"에서 아래 블록을 추가한다.

```jsonc
"[markdown]": {
  "editor.formatOnSave": false,
  "editor.formatOnPaste": false,
  "editor.formatOnType": false
}
```

언어별 블록이 전역 값을 덮어쓰므로 다른 파일(.vue, .ts 등)은 그대로 포매팅된다.

다른 방법:

| 방법 | 범위 | 비고 |
|---|---|---|
| `"[markdown]"` 블록 (위) | 내 VS Code 전체 | 수동 포매팅(`Shift+Alt+F`)은 여전히 가능 |
| 리포 `.vscode/settings.json`에 같은 블록 | 그 리포만 | 설정 파일이 git 제외 대상이면 로컬 전용 |
| `.prettierignore`에 `*.md` | 그 리포만 | 에디터뿐 아니라 CLI(`prettier --write`)에서도 md가 빠진다 |
| `Cmd+Shift+P` → "File: Save without Formatting" | 한 번만 | 설정 변경 없음 |
