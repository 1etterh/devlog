---
title: VS Code와 대비되는 Orca만의 특장점
type: archive
tags: [archive, orca, vscode, coding_agent, git_worktree]
draft: true
---

핵심 차이는 **작업의 중심**이다. VS Code는 내가 코드를 편집하는 도구에 에이전트가 붙은 것이고, Orca는 여러 에이전트에게 일을 맡기고 감독하는 도구에 편집기가 붙은 것이다.

**Orca가 앞서는 부분**

| 특장점 | 내용 |
|---|---|
| 에이전트를 가리지 않음 | 터미널에서 도는 CLI 에이전트면 무엇이든 실행한다. 같은 대화를 채팅 UI와 원본 CLI 사이에서 맥락을 유지한 채 옮길 수 있다 |
| 에이전트가 Orca를 조작 | `orca` CLI로 에이전트가 직접 worktree를 만들고, 작업자 에이전트를 띄우고, 브라우저를 조작한다. 큰 작업을 나눠 맡기고 결과를 모으는 구성이 기본 기능이다 |
| 모바일 앱 | 에이전트가 입력을 기다리면 폰으로 알림이 오고, 바로 답장할 수 있다 |
| 봇과 예약 실행 | Slack·Linear·GitHub에서 요청하면 내 Claude Code나 Codex로 작업해 PR을 만든다. 일정이나 PR 생성·체크 실패로도 실행된다 |

**더 이상 Orca만의 장점이 아닌 부분**

- **병렬 에이전트 + worktree 격리**: Orca의 대표 기능이지만, VS Code도 Agents window에서 세션별 worktree를 지원하고 Copilot·Claude·Codex를 쓸 수 있다.
- **원격 SSH 작업**: VS Code도 Remote-SSH로 된다. Orca의 차이는 작업별로 실행할 머신을 고르는 흐름이다.

**VS Code가 나은 부분**: 디버거, 언어 지원, 확장 생태계의 폭과 성숙도. 직접 코드를 읽고 고치는 시간이 길수록 유리하다.

**선택 기준**: 에이전트를 동시에 2~3개 이상 돌리거나 자리를 비운 동안에도 일을 시킨다면 Orca, 에이전트 하나와 함께 직접 편집·디버깅한다면 VS Code가 낫다. 같은 저장소를 둘 다 열 수 있으니, 에이전트 실행과 검토는 Orca, 디버깅은 VS Code로 나눠 써도 된다.

출처: [Orca README](https://github.com/stablyai/orca), [VS Code Agents window](https://code.visualstudio.com/docs/agents/agents-window), [VS Code worktrees](https://code.visualstudio.com/docs/agents/run/worktrees), [Help Net Security](https://www.helpnetsecurity.com/2026/07/16/vs-visual-studio-code-agent-host/)
