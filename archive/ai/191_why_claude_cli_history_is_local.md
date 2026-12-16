---
title: Claude CLI와 앱은 왜 대화 저장 위치가 다를까
type: archive
tags: [archive, claude_code, chat_history, local_storage]
draft: true
---

**작업이 실행되는 곳이 다르기 때문입니다.** 앱의 일반 채팅은 서버에서 돌아가는 웹 서비스이고, CLI는 내 PC의 파일과 터미널을 다루는 로컬 프로그램입니다. 대화 기록도 각자 실행되는 쪽에 남습니다.

| | 앱 일반 채팅 (claude.ai) | Claude Code CLI |
|---|---|---|
| 실행 위치 | Anthropic 서버 | 내 PC |
| 기록 원본 | 서버(계정에 연결) | `~/.claude/projects/`의 `.jsonl` 파일 |
| 다른 기기에서 이어 하기 | 로그인만 하면 됨 | 기본은 안 됨 |
| 기록에 담기는 것 | 주로 대화와 첨부 파일 | 대화 + 읽은 코드 + 명령 실행 결과 |

CLI 대화는 그 PC의 폴더, 파일, git 상태에 묶여 있습니다. 다른 기기에서 대화만 열어도 코드가 없으면 이어서 작업하기 어렵습니다. 기록에 소스 코드와 명령 출력이 그대로 들어가는 점도 로컬 저장이 어울리는 이유입니다. 다만 이 이유들은 구조를 보고 한 해석이고, Anthropic이 공식으로 밝힌 이유를 확인한 것은 아닙니다.

**오해하기 쉬운 점**

- **로컬 저장이어도 내용은 서버로 갑니다.** 모델이 서버에 있어서 질문과 Claude가 읽은 코드가 전송됩니다. 서버 보관 기간은 개인 요금제 기준 30일이고, 모델 개선에 데이터 사용을 허용했다면 5년입니다. 이 보관분은 앱의 채팅 목록처럼 꺼내 볼 수 있는 기록이 아닙니다.
- **앱이라고 전부 온라인 저장은 아닙니다.** 데스크톱 앱의 Code 탭에서 로컬 세션을 열면 CLI처럼 내 PC에서 실행됩니다.
- **Claude Code도 온라인에 저장할 수 있습니다.** 클라우드 세션(claude.ai/code)은 기록이 서버에 저장되고, Remote Control을 연결한 로컬 세션도 기기 간 동기화를 위해 서버에 저장됩니다.

CLI 기록은 기본 30일이 지나면 지워지며, `cleanupPeriodDays` 설정으로 기간을 늘릴 수 있습니다. 서버에 사본이 없으므로 PC를 바꿀 때는 `~/.claude/projects/`를 직접 백업해야 합니다.

출처: [Claude Code Data usage](https://code.claude.com/docs/en/data-usage)

## 꼬리 질문: 그럼 웹에서는 못 보고 본사에서만 보는 건가?

**웹에서 못 보는 것은 맞지만, 본사 직원이 자유롭게 보는 것도 아닙니다.** 공식 문서에 따르면 Anthropic 직원은 기본적으로 대화를 볼 수 없고, 예외는 두 가지입니다.

- **내가 동의한 경우**: 피드백을 보내면서 대화를 공유했을 때
- **이용 정책 위반을 검토하는 경우**: Trust & Safety 팀의 지정된 담당자가 필요한 범위에서만 확인

위반으로 자동 감지된 대화는 입력과 출력이 최대 2년 보관됩니다. 모델 개선에 데이터 사용을 허용했다면 비식별 처리된 형태로 최대 5년간 학습에 쓰일 수 있습니다.

CLI 대화를 다시 보려면 내 PC에서 `claude --resume`으로 엽니다. claude.ai의 데이터 내보내기에 CLI 대화가 포함되는지는 문서에 나와 있지 않아 확인하지 못했습니다.

출처: [개인정보 보호 방식](https://privacy.claude.com/en/articles/10458704-how-does-anthropic-protect-the-personal-data-of-claude-users), [데이터 보관 기간](https://privacy.claude.com/en/articles/10023548-how-long-do-you-store-my-data)
