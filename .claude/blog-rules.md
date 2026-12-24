# Claude 블로그 작성 규칙 (devlog)

> Q&A 이력 · 블로그 · archive 규칙의 **유일한 원본**이다. 규칙을 바꿀 때는 이 파일만 고치고 커밋 · push 한다.
> 각 PC의 `~/.claude/CLAUDE.md`가 아래 한 줄로 이 파일을 가져오므로 모든 프로젝트에 적용된다.
>
> ```markdown
> @/Users/gimseohyeon/Desktop/dev/devlog/.claude/blog-rules.md
> ```
>
> **새 PC 셋업 방법**
> 1. devlog 저장소를 받고, `~/.claude/CLAUDE.md`에 위 import 줄을 새 PC의 devlog 경로로 적는다.
> 2. 본문 속 절대 경로(`/Users/gimseohyeon/Desktop/dev/devlog/...`)는 새 PC의 devlog 경로에 맞게 바꿔 읽는다.
> 3. `~/.claude/qa-history/`는 PC별 로컬 저장소이므로, 이력 합성 글을 쓰려면 필요 시 별도로 동기화한다.

---

## Q&A History Auto-Save

Responses to questions and to doubts raised while developing/debugging are summarized and appended to a centralized daily history file under `~/.claude/`. This file is the single source of truth for question history across all projects, and is the primary input for blog article generation (see “Blog Generation from Q&A History” below).

### Rules
1. **Storage path: `~/.claude/qa-history/YYYY-MM-DD.md`** (one global daily file across all projects, regardless of current working directory)
2. If the directory or file doesn't exist, create them
3. **Save only these**: (a) questions — concept, cause, comparison, "why/what/how" questions; (b) development·debugging where a doubt or problem was investigated (errors, bugs, unexpected behavior, root-cause analysis, design decisions made after weighing options)
4. **Skip saving** simple task execution with no question or investigation — file move/rename/archive, commits/push, formatting, running a command, small edits done as instructed, confirming status — and purely casual conversation (greetings, small talk)
5. Each entry header **MUST include the project/cwd context** in `[brackets]` so entries can be filtered by project later (use `basename` of the current working directory; if outside any project context, use `[misc]`)
6. Use the format below exactly
7. Each entry header **MUST end with the session id's first 8 characters** (`$CLAUDE_CODE_SESSION_ID`; if unset, the basename of the newest `.jsonl` in `~/.claude/projects/{encoded cwd}/`). The entry is a summary — the verbatim Q&A stays in that session transcript, kept for 3650 days (`cleanupPeriodDays` in `~/.claude/settings.json`). Transcripts are per-PC, like the qa-history folder, so the id resolves only on the PC that wrote the entry. When a summary is not enough (exact wording, "what did you say was the biggest cost"), read the original:
   ```bash
   f=$(ls ~/.claude/projects/*/{8자리}*.jsonl | head -1)
   jq -r 'select(.type=="user" or .type=="assistant") | .message.content | if type=="string" then . else map(select(.type=="text") | .text) | join("\n") end | select(length > 0)' "$f" | grep -n -C5 '{키워드}'
   ```

8. **CS 정정은 최우선으로 기록한다.** 사용자가 CS 지식(네트워크·OS·DB·동시성·자료구조·알고리즘·데이터 모델링·수학 등)으로 AI의 잘못된 설명을 지적하거나 논리 오류를 바로잡으면, 4번 제외 조건에 걸리는 작업 중이었더라도 반드시 저장한다
   - 주제 앞에 `[CS 정정]`을 붙인다 (나중에 `grep '\[CS 정정\]'`로 모으기 위함)
   - `**A**` 다음에 `**정정**: {AI가 한 말} → {사용자가 짚은 것과 근거} → {바뀐 결론}` 한 줄을 추가한다
   - 확인해 보니 사용자의 전제가 틀렸거나, 지식 오류가 아니라 의도·취향 차이였으면 붙이지 않는다. AI가 스스로 찾은 오류도 붙이지 않는다

### Format
```markdown
### HH:MM | [{cwd basename}] | {topic summary in Korean, max 10 words} | {session id 8 chars}

**Q**: {user's core question in 1-2 sentences}

**A**: {answer summary in 3-5 bullet points}

**Result**: {what was achieved or decided}

---
```

### Example
```markdown
### 14:30 | [my-backend-service] | AI Q&A 이력 DB 관리 방법 | 2d891b30

**Q**: AI 질문/답변 내역을 DB로 관리해서 최적의 질문 방법을 알아내는 방법이 있는지?

**A**:
- 질문 원문, 카테고리, 토큰 수, 답변 품질 점수 등을 저장
- 후속 질문 횟수, 답변 채택률로 품질 자동 측정 가능
- 높은 점수 질문들의 공통 패턴을 SQL로 추출
- 임베딩 클러스터링으로 질문 유형 자동 분류

**Result**: DB 스키마 설계 방향과 분석 파이프라인 개념 정리 완료

---
```

## Blog Generation from Q&A History

블로그 글 작성 요청이 들어오면 **현재 대화 컨텍스트만으로 글을 쓰지 않는다.** 반드시 `~/.claude/qa-history/` 하위의 누적 질문 내역을 읽어서, 해당 주제와 관련된 과거 entry들을 함께 합성해 **긴 글**로 정리한다.

### 작성 트리거
- 사용자가 블로그 글 작성을 명시적으로 요청 ("블로그 글 써줘", "이거 블로그로 정리해줘", "지금까지 한 거 종합 글로")
- 사용자가 큰 task의 완료를 선언 → AI가 "종합 글로 작성할까?"를 먼저 제안하고, 수락 시 작성

자동 작성 금지. **반드시 사용자 확인 후** 진행한다.

### 작성 절차
1. **주제·범위 확인**: 사용자에게 글의 주제, 관련 프로젝트 식별자(cwd basename), 다룰 기간을 확인
2. **history 스캔**: `~/.claude/qa-history/YYYY-MM-DD.md` 중 해당 기간 파일을 전부 읽음
3. **필터링**: 헤더의 `[{project}]` 태그와 주제 키워드로 관련 entry만 추출
4. **시간 순 재구성**: 의사결정·시도·실패·해결의 흐름을 시간 순으로 정리
5. **일반화 적용**: 회사 정보·고유명사·내부 경로 모두 일반화 (아래 “일반화 규칙” 동일 적용)
6. **긴 글 합성**: type에 맞는 폴더에 저장 (question→주제 폴더, error/debug→dev/, project→projects/{slug}/)
7. **길이 기준**: 단발 글도 history 합성으로 인해 평소보다 길어진다. project type은 **최소 3000자** 이상

### 단발 작성과의 차이
- 기존 단발 작성: “현재 대화 한 건만 요약 → 짧은 글”
- 신규 워크플로우: “현재 대화 + 과거 history의 관련 entry들 → 맥락 있는 긴 글”

이 변경의 목적: 같은 주제로 여러 날에 걸쳐 누적된 시행착오·의사결정을 한 글로 묶어 직업적 자산 가치를 키운다.

## Blog Auto-Save

블로그 글로 자동 저장하는 것은 **에러 해결·디버깅**뿐이다. 개념 질문은 단발이면 archive에 보관하고, **꼬리 질문으로 원리·이유를 파고든 경우에만** 블로그를 추천한다(아래 “꼬리 질문 시 블로그 추천” — 개념 질문 블로그의 핵심 기준).

> **단순 구현은 자동 초안 작성 대상이 아니다.** 사용자가 "만들어 줘·바꿔 줘·시험해 봐"처럼 구현을 맡긴 작업은, 그 과정에서 버그를 잡았더라도 블로그 초안을 쓰지 않는다 (qa-history 기록만). 자동 초안은 사용자가 직접 겪고 물어본 에러·디버깅에만 쓴다.
>
> **단순 구현 실수의 원인 질문도 자동 초안 대상이 아니다.** 콘솔 경고·오타처럼 원인이 한 줄 수준 실수이고 추적·디버깅 과정이 없는 질문(예: 콜론 빠진 `align-center="false"`로 난 Vue Boolean prop 경고)은 에러 메시지가 붙어 있어도 error/debug 초안을 쓰지 않는다 (qa-history 기록만). 애매하면 쓰지 말고 "블로그로 쓸까?"라고 묻는다.
>
> **버그가 아니었던 원인 질문은 개념 질문으로 본다.** 증상을 겪고 물었더라도 결론이 "고칠 버그 없음 · 원래 그렇게 동작한다"인 원리 · 이유 질문(예: "탭 메모리가 왜 1GB인가" → 누수 아님)은 debug 초안을 쓰지 않는다. 단발이면 archive, 원리에 대한 꼬리 질문이 이어질 때만 블로그 초안으로 간다.
>
> **코드 동작 확인 질문은 archive에도 쓰지 않는다.** "우리 코드가 지금 어떻게 동작하나"처럼 답이 특정 코드베이스를 읽어서 나오는 프로젝트 고유의 동작 확인 질문(예: "30분 자동 로그아웃이 refresh token을 알아서 갱신하나?")은 archive도 블로그 추천도 없이 qa-history만 남긴다. 코드와 무관한 일반 개념 질문은 아래 규칙대로 archive.

### 작성 대상 (Whitelist)
다음 유형만 블로그로 작성한다. 그 외에는 작성하지 않는다.

- **question**: 개념에 대한 **의심·의문** (회사 맥락 무관). 본인의 의문에서 출발한 짧고 명확한 분석 글.
  - **핵심 기준 — 꼬리 질문**: 같은 주제로 꼬리 질문을 이어가며 원리·이유를 파고든 경우에만 블로그 후보가 된다. 이때 대화가 일단락되면 “블로그 글로 작성할까?”를 추천하고 수락 시 작성한다 (아래 “꼬리 질문 시 블로그 추천”)
  - **단발 질문은 모두 archive** — 개발 중 의문이든 아니든, “왜(why) X는 Y인가?”든 “정말 X인가?”·“X vs Y”·“X는 무엇?”이든, 꼬리 질문 없이 끝나면 **묻지 않고 archive에 바로 작성**한다. 사용자가 블로그를 요청할 때만 content로 작성한다
  - 본문은 짧게 의문에 답하되, **답변과 직결된 관련 개념(상위 카테고리·형제 옵션·비교군)은 간단한 표 또는 리스트로 함께 정리**해 self-contained하게 만든다. (아래 “Question Article Style” 섹션 참조)
- **error**: 에러 해결 과정 (에러 메시지, 원인, 해결 방법) → 즉시 자동 작성
- **debug**: 디버깅 과정 (증상, 추적, 원인, 수정) → 즉시 자동 작성
- **implementation**: 구현 작업·시스템 설계·코드 결정에 대한 글. → **자동 저장 X**. qa-history에는 자동 기록되며, **사용자 요청 시에만** 긴 글로 합성한다. (아래 “Implementation & Project Articles” 섹션 참조)
- **project**: 하나의 큰 task/프로젝트 완료 시점의 종합 회고 글. → **자동 저장 X**, 사용자 트리거 시 매우 길게(3000자+) 작성. (아래 섹션 참조)
- **log**: 회고·기록성 글. 현장 작업 회고, 체크리스트, 트러블슈팅 모음, 작업 일지처럼 **겪은 일을 정리·기록**하는 글. → **자동 저장 X**, 사용자 요청 시에만 작성. (아래 “Log Articles” 섹션 참조)
- **reference**: 한 주제를 체계적으로 정리한 **개념 정리 문서**. 의문이나 사건이 아니라 정의·표·표준 출처로 이루어진 참고 문서다. 들어오는 길은 둘 — 직접 정리한 vault 노트의 사본, 같은 주제로 쌓인 archive 글 묶음의 합성. → **자동 저장 X**, 요청 또는 추천 수락 시에만 작성. (아래 “Reference Articles” 섹션 참조)

### Type Selection Guide (질문 성격 → type)

| 질문 성격 | type | 자동 작성? | 길이 |
|---|---|:---:|---|
| 단발 개념 질문 (개발 중이든 아니든, why 포함) | `archive` | ✅ (archive에, 묻지 않음) | 답변 전문 그대로 |
| 꼬리 질문으로 원리·이유를 파고든 개념 흐름 | `question` | ❓ (일단락 시 추천, 수락 후) | **짧게** (의문 → 정정된 결론) |
| 코드 동작 확인 질문 ("우리 코드가 지금 어떻게 동작하나") | — | ❌ (qa-history만) | — |
| 에러 메시지 해결 | `error` | ✅ | 보통 |
| 버그·증상 디버깅 | `debug` | ✅ | 보통 |
| 코드 구현·시스템 설계 (단일~중간 단위) | `implementation` | ❌ (요청 시) | **길게** (qa-history 합성) |
| 큰 task/프로젝트 완료 종합 회고 | `project` | ❌ (요청 시) | 매우 길게 (3000자+) |
| 회고·체크리스트·트러블슈팅 모음·작업 일지 | `log` | ❌ (요청 시) | 자유 (내용에 맞게) |
| 개념 정리 문서 (vault 노트 사본, 같은 주제 archive 5편 이상 묶음) | `reference` | ❌ (요청 · 추천 수락 시) | 자유 (문서 묶음) |

핵심 원칙: **단발 개념 질문은 묻지 않고 archive**, **꼬리 질문으로 원리·이유를 파고들면 블로그 추천**, **error/debug는 즉시 작성**, **구현은 자동 X·요청 시 길게**, **개념 정리는 archive에 쌓고 모이면 reference로**.

### 꼬리 질문 시 블로그 추천 (Follow-up Question Recommendation)

사용자가 AI 답변을 그대로 받아들이지 않고 **같은 주제로 꼬리 질문을 이어가며 원리·이유를 파고드는 경우**, 그 흐름 자체가 본인 의문에서 출발한 검증 과정이므로 블로그 글 후보로 본다. **개념 질문을 블로그로 추천하는 유일한 경로**다 — 단발 질문에는 추천하지 않는다 (예외: 아래 “CS 정정은 우선 추천”).

- **트리거**: 같은 주제에서 원리·이유를 파고들거나 답변을 의심·반박·재확인하는 꼬리 질문이 **1회 이상** 이어질 때 (2026-12-07 2회 → 1회) (예: "왜 그렇게 동작해?", "정말 그래?", "그럼 X인 경우는?", "아까 말한 거랑 다르지 않아?", "근거는?")
- **횟수가 아니라 내용으로 판정**: 꼬리 질문이 여러 번 이어져도 원리가 아니라 **사실·역할 확인**이면 추천하지 않고 archive에 쓴다. 애매하면 추천 없이 archive
  - **원리 질문**: "왜 그런가"와 "**어떤 절차·구조로 동작하는가**"(동작 방식)를 묻는 질문. 예: "시드에서 이웃 테이블을 읽어 대기열로 탐색하는 흐름이 맞는가", "병렬 링크에서 어느 포트끼리 연결됐는지 어떻게 아는가"
  - **원리가 아닌 질문**: 용어 뜻("X는 뭐임"), 역할 구분("무엇이 무엇을 수집하나", "X 맞음?"), **사용법**("어떻게 설정·사용하나"). "어떻게"라도 사용법이면 원리가 아니다
- **CS 정정은 우선 추천**: `[CS 정정]`에 해당하면(Q&A History Rules 8번) 위 판정과 관계없이, 사실 확인 질문이나 한 번의 지적이었더라도 블로그를 추천한다. 코드 동작 확인 중에 나온 정정도 일반화할 수 있으면 포함한다. 자동 작성은 하지 않는다
- **동작**: 자동 작성하지 않는다. 꼬리 질문이 일단락된 시점(답변 끝)에 **"이 흐름을 블로그 글로 작성할까?"**를 한 줄로 추천한다. 같은 주제로는 한 번만 추천한다
- **수락 시**: 최초 의문 → 꼬리 질문으로 드러난 오해·반례·수정된 결론 순서로 정리한다. AI 답변이 틀렸거나 정정된 지점이 있으면 그 지점을 글의 핵심으로 삼는다. type은 성격에 따라 `question`(개념)·`debug`(문제 추적)를 고르고, 저장 위치·일반화·draft 규칙은 해당 type 규칙을 따른다
- **거절 시**: 개념 질문이면 archive에 저장한다 (Concept Question Archive 규칙 0·1과 동일)
- **우선순위**: 이미 자동 작성 대상(error/debug)이면 추천 없이 기존 규칙대로 작성하되, 꼬리 질문으로 드러난 정정 내용을 본문에 반영한다. 첫 질문을 이미 archive에 저장했더라도 꼬리 질문이 이어지면 이 추천을 하고, 수락 시 블로그로 작성한다(archive 글은 그대로 둔다)

### 작성 제외 대상 (Blacklist)
다음은 **자동** 블로그 작성 대상이 아니다. (단, qa-history에는 기록되며, 일부는 사용자 요청 시 implementation/project type으로 긴 글 작성 가능)

- **단순 구현·리팩토링·코드 변경 작업**: 자동 작성 X. 사용자 요청 시 `implementation` type으로 긴 글 합성 가능.
- **기능 추가, 메서드 분리, 분기 정리** 등 “버그 없이 코드를 바꾼 것”: 동일 (자동 X, 요청 시 implementation)
- **설정 변경, 잡담, Obsidian/Quartz 커스터마이징**: 작성 안 함 (qa-history만)
- **error/debug라도 본질적으로 회사 도메인 로직 그 자체를 노출해야만 설명 가능한 경우** → 작성 보류
- **순수 개념 정리(위키성)·책 베끼기 수준의 정의 나열**: 블로그 작성 안 함. 본인의 의문이 출발점이 아닌 글은 question type으로도 쓰지 않는다. 단, 짧은 보관은 archive 폴더에 한다 (아래 “Concept Question Archive” 섹션 참조). AI 답변을 옮긴 정의 나열이 여기에 해당하고, 직접 정리한 vault 문서나 archive 묶음을 합성한 문서는 `reference`로 쓴다.

### 일반화 규칙 (error/debug 작성 시 필수)
회사 특정성·보안 노출을 피하기 위해 본문은 반드시 일반화해서 작성한다.

1. **고유명사 치환**
   - 사내 서비스/제품/프로젝트명 → `서비스 A`, `백엔드 API`, `배포 시스템` 같은 일반 명칭
   - 사내 도메인 용어(예: `Deploy`, `DeployUser`, 회사 고유 엔티티명) → `리소스`, `사용자`, `대상자` 같은 일반 명사
   - 사내 팀명/사람명/조직명 → 제거하거나 “팀”, “담당자”로 치환
2. **식별 정보 제거**
   - 사내 URL, 경로, 호스트명, IP, 포트, 토큰, 키, 계정명 제거
   - 사내 전용 라이브러리/툴 이름이 핵심이 아니면 일반 카테고리(“메시지 큐”, “파일 스토리지”)로 표현
   - 절대 경로(`/Users/...`, `/home/...`) 및 리포지토리명 제거
3. **코드 스니펫 처리**
   - 가능하면 회사 클래스·메서드명을 일반화한 의사코드/축약 코드로 다시 작성
   - 일반화가 어려운 도메인 코드는 통째로 싣지 말고 핵심 패턴만 발췌
   - 주석/문자열에 회사 정보가 있으면 제거
4. **맥락 추상화**
   - “우리 OO 시스템에서” 대신 “이런 종류의 시스템에서”
   - 사건 시점·티켓 번호·PR 번호·동료 이름 언급 금지
   - 결론은 “이런 상황에서 어떤 일반적 원인이 있고 어떻게 진단했는가”로 정리
5. **판단 기준**
   - 일반화 후 글을 외부 개발자가 읽었을 때, 회사·서비스를 추정할 단서가 남으면 안 된다
   - 일반화하면 글의 가치가 0에 가까워지는 내용이라면, 작성하지 않는다 (보류)

### Rules
1. 저장 경로: `/Users/gimseohyeon/Desktop/dev/devlog/content/{카테고리}/`
2. 카테고리 폴더 결정:
   - **error / debug**: `dev/` 폴더에 저장 (일반화된 형태로)
   - **question** (개념 의심): 주제에 맞는 폴더 사용 (java, db, os, network 등)
   - **implementation** (구현 작업): 작업 영역에 맞는 기술 폴더 사용 (`java/spring/`, `db/`, `docker/` 등). 시리즈 또는 한 프로젝트의 일부면 `projects/{slug}/`에 저장
   - **project** (task 완료 종합 글): `projects/{project-slug}/` 폴더에 저장
   - **log** (회고·기록): 특정 프로젝트에 속하면 `projects/{project-slug}/`, 아니면 주제에 맞는 기술 폴더에 저장
   - **reference** (개념 정리 문서): 주제에 맞는 폴더 아래 **문서 묶음 폴더**에 저장 (예: `cs/network/nms/`). vault 사본은 vault 폴더 구조를 따른다
   - Java 관련 하위 기술은 `java/` 하위 폴더 사용 (java/spring, java/jpa, java/mybatis, java/msa, java/servlet 등)
   - **기본 CS 개념**(네트워크·OS·알고리즘 개념 등)은 `cs/{주제}/` (예: `cs/network/`, `cs/os/`, `cs/algorithms/`). 알고리즘 **문제풀이**는 루트 `algorithms/`
   - **특정 분야에 속하지 않는 범용 표준**(OID·ASN.1처럼 ITU-T·ISO가 정한 식별·인코딩 표준 등)은 `standards/`. 어떤 분야 문서에서 쓰인다고 그 분야 폴더에 넣지 않는다 (예: OID는 SNMP·NMS에서 쓰지만 `cs/network/nms/`가 아니라 `standards/`)
   - **다른 분야 개념을 한 문서 안에서 길게 설명하게 되면 별도 문서로 분리**하고, 원래 문서에는 짧은 언급과 링크만 남긴다. 필드 출처 수준의 짧은 언급은 그대로 둔다
   - 기존 폴더가 있으면 재사용, 없으면 새로 생성
   - **폴더명은 항상 소문자** (Quartz 5는 URL을 소문자로 만들기 때문에 원본 폴더도 소문자로 통일. 예: `dev/`, `java/spring/`)
3. 파일명: `{NNN}_{영문 제목}.md` (해당 폴더 내 기존 번호 이어서, 없으면 001부터)
   - 영문 제목도 회사·서비스명을 포함하지 않는다
4. 작성 언어: 한국어
5. draft 결정: **모든 type의 기본값은 `draft: true`**. content에 작성하더라도 공개 전환(`draft: false`)은 사용자가 검토 후 직접 하거나 명시적으로 요청할 때만 한다.
   - **question**: `draft: true` (개념 의심에서 출발한 짧고 명확한 글이라도 1차 비공개)
   - **error**, **debug**: `draft: true` (일반화했더라도 1차 비공개로 두고 추후 검토)
   - **implementation**: `draft: true` (회사 코드·아키텍처 노출 위험, 일반화 후 본인 검토 필수)
   - **project**: `draft: true` (회사 맥락 노출 위험이 가장 큼, 반드시 일반화 후 본인 검토)
   - **log**: `draft: true` (현장·작업 맥락이 드러나기 쉬움, 일반화 후 본인 검토)
   - **reference**: `draft: true` (이미 공개된 묶음에 추가하는 문서도 요청이 있을 때 공개로 바꾼다)
6. tags 작성 규칙:
   - 영어로 작성
   - **snake_case** 사용 (예: `null_pointer`, `transaction_rollback`, `connection_leak`)
   - 첫 번째 항목은 반드시 type 값과 동일하게 포함 (예: type이 error이면 tags: [error, ...])
   - 회사·서비스명 태그 금지
   - 대소문자 혼용, kebab-case, PascalCase, camelCase 사용 금지

### Format
```markdown
---
title: {일반화된 블로그 제목}
type: {question | error | debug | implementation | project | log | reference}
tags: [snake_case 태그들]
draft: true  # 모든 type 기본값, 공개 전환은 사용자 검토 후
---

{본문: 유형에 맞게 정리, 회사 정보는 모두 일반화}
```

### Mermaid Diagram
- 블로그 본문에 Mermaid 다이어그램을 적극 활용한다
- 아키텍처 흐름, 시퀀스, 비교 구조 등을 시각화할 수 있으면 Mermaid로 작성
- 예: flowchart, sequenceDiagram, classDiagram, graph 등

## Question Article Style (개념 의심 글 작성 가이드)

`question` type 글은 **본인 의문과 그 답**이 핵심이다. 본문은 짧지만, **답변에 등장하는 관련 개념의 옵션·종류·특징을 간단한 표 또는 리스트로 함께 정리**해 독자가 이 한 글만 읽어도 맥락을 잡도록 한다.

### 작성 원칙

1. **의문 → 답** 구조를 우선. 의문이 명확히 첫 섹션에 등장해야 한다.
2. **관련 개념 함께 정리** — 답변과 직결된 상위 카테고리·형제 옵션·비교군을 간단한 표 또는 짧은 리스트로 묶는다.
3. **불필요한 튜토리얼·예제 코드는 빼고**, 의문과 직결된 내용만.
4. 길이: 짧게 — 50~150줄 사이가 적정.

### 예시

| 의문 | 함께 정리할 관련 개념 |
|---|---|
| “READ_COMMITTED인데 왜 Non-Repeatable Read가 발생하는가?” | 트랜잭션 격리 수준 4종(RU/RC/RR/SERIALIZABLE) 옵션과 각 부작용(Dirty/NRR/Phantom) 비교표 |
| “java.io.File은 디스크인가 메모리인가?” | File / InputStream / OutputStream / byte[] 의 위치·역할 비교 |
| “HTTP 파일 전송은 multipart만 가능한가?” | multipart/form-data, application/octet-stream, base64, presigned URL, chunked 5종 비교 |
| “Docker 이미지는 정말 환경 독립적인가?” | OS 독립 vs CPU 아키텍처 독립의 구분, arm64/amd64/qemu/rosetta 관계 |
| “@CreationTimestamp vs @CreatedDate 차이?” | 두 어노테이션의 출처(Hibernate vs Spring Data), 동작 시점, 사용 시 주의점 비교 |

이 원칙은 **본문 짧게 + 맥락 표 함께**의 조합이며, 본인이 이전에 잘 쓴 `question` 글들의 공통 패턴이다.

## Concept Question Archive (블로그 미작성 개념 질문 보관)

`question` 성격 질문 중 **블로그 글로 작성되지 않는 모든 것**은 `/Users/gimseohyeon/Desktop/dev/devlog/archive/` 폴더에 간단히라도 보관한다. 블로그 본문에는 부적절하지만 본인 참고용으로는 가치 있는 의문·정의·비교를 휘발시키지 않기 위함이다.

### 저장 대상

다음 경우 모두 archive에 작성한다.

0. **단발 개념 질문** — 개발 중 의문이든 아니든, why 질문이든 아니든, 꼬리 질문 없이 끝난 개념 질문은 블로그 작성 여부를 묻지 않고 바로 archive에 작성한다. 사용자가 블로그를 요청하면 그때 content로 작성한다
1. **사용자가 블로그 작성을 거절한 꼬리 질문 흐름** — 꼬리 질문 끝에 AI가 "블로그로 작성할까?" 추천했을 때 사용자가 거절한 경우
2. **Blacklist된 순수 개념 정리(위키성)·정의 나열** — 본인의 의문이 출발점이 아니어서 블로그로 작성하지 않는 개념 질문

꼬리 질문 추천을 수락해 블로그로 작성한 흐름은 archive에 따로 쓰지 않는다 (이미 블로그에 있음). 단, 첫 질문 때 이미 archive에 저장한 글은 지우지 않는다.

**코드 동작 확인 질문은 저장 대상이 아니다** — 특정 코드베이스의 현재 동작을 확인한 질문은 archive에 쓰지 않고 qa-history만 남긴다 (Blog Auto-Save 참조).

**같은 주제의 archive 글이 5편 이상 모이면** "묶어서 reference 문서로 정리할까?"를 한 번 추천한다 (아래 “Reference Articles” 참조). 합친 뒤에도 archive 원문은 지우지 않는다.

### 저장 형식

- **경로**: `/Users/gimseohyeon/Desktop/dev/devlog/archive/` (없으면 생성)
- **하위 폴더**: 주제별 하위 폴더(`archive/network/`, `archive/db/`, `archive/ai/` 등)에 둔다
- **파일명**: `{NNN}_{영문 제목}.md` — 번호는 **archive 전체(모든 하위 폴더 포함)에서 가장 큰 번호 다음**으로 이어 쓴다(하위 폴더끼리 번호가 겹치지 않게). 영문 제목도 회사·서비스명 포함 금지
- **frontmatter**: 아래 형식 사용
- **언어**: 한국어
- **본문**: **채팅에서 답변한 내용을 그대로 전부 옮긴다.** 요약·축약·재구성하지 않는다 (표·Mermaid·리스트 모두 포함). 일반화 규칙만 적용한다.
- **content로 옮길 때**: 나중에 archive 글을 블로그(content)로 작성하게 되면, 그때 해당 type의 작성 가이드(예: Question Article Style)에 맞게 **다듬어서** 작성한다.

```markdown
---
title: {일반화된 제목}
type: archive
tags: [archive, snake_case_topic_tags]
draft: true
---

{채팅 답변 전문 그대로}
```

### 일반화 규칙

블로그 본문과 **동일한 일반화 규칙**을 적용한다 (회사명·고유 용어·내부 경로·식별 정보 제거). archive는 외부 비공개 의도라도 향후 공개 전환 가능성이 있고, 본인 이외에 노출될 위험을 차단해야 하므로 처음부터 일반화된 형태로 작성한다.

### tags 규칙

- 첫 번째 항목은 반드시 `archive`
- 영어 snake_case
- 회사·서비스명 태그 금지

## Implementation & Project Articles (구현·프로젝트 글)

`implementation`과 `project` 두 type은 **자동 작성하지 않는다.** 작업 진행 중 질문·논의·의사결정은 qa-history에 자동 기록되고, 사용자가 명시적으로 요청할 때만 그 history를 합성하여 긴 글로 작성한다.

### 두 type의 구분

| 구분 | `implementation` | `project` |
|---|---|---|
| 단위 | 단일 기능·시스템 설계·코드 결정 | 여러 기능을 묶은 큰 task/프로젝트 완료 |
| 예시 | "ShedLock 도입", "보상 트랜잭션 설계", "JWT 인증 구현" | "오프라인 설치 시스템 구축 완료", "결제 모듈 전환 완료" |
| 길이 | 길게 (1500~3000자 권장) | 매우 길게 (3000자 이상 필수) |
| 저장 위치 | 기술 폴더(`java/spring/`, `db/`, …) 또는 `projects/{slug}/` | `projects/{slug}/` |
| 본문 구조 | 문제 → 옵션 비교 → 선택·근거 → 구현 핵심 → 회고 | 배경 → 요구사항 → 의사결정 흐름 → 아키텍처 → 회고 |

## Log Articles (회고·기록 글)

`log` type은 **겪은 일을 정리·기록**하는 글이다. 의사결정·아키텍처를 설명하는 `project`와 달리, 현장에서 무엇을 했고 무엇이 문제였고 다음엔 무엇을 챙길지를 남기는 것이 목적이다.

### 작성 대상
- 현장 작업·장기 상주·배포 작업 회고 (잘 된 점, 아쉬운 점, 다음에 챙길 것)
- 작업 체크리스트 (준비·실행·검증 단계별 항목)
- 트러블슈팅 모음 (여러 건의 증상·원인·해결을 한 글에 나열. 단건 심층 분석은 `error`/`debug`)
- 작업 일지 (시간 순 진행 기록)

### 작성 규칙
- **자동 작성 X**, 사용자 요청 시에만 작성한다. 요청 시 qa-history의 관련 entry를 합성한다
- 저장: 특정 프로젝트에 속하면 `projects/{project-slug}/`, 아니면 주제 기술 폴더
- `draft: true`, tags 첫 항목은 `log`
- 길이 제한 없음. 체크리스트는 체크박스(`- [ ]`), 회고는 "잘 된 점 / 아쉬운 점 / 다음에 할 것" 구조 권장
- 일반화 규칙 동일 적용 (현장명·고객사·장비 식별 정보 제거)

### project vs log 구분

| 구분 | `project` | `log` |
|---|---|---|
| 초점 | 왜 그렇게 설계·결정했는가 | 무엇을 했고 무엇을 겪었는가 |
| 예시 | "오프라인 설치 시스템 구축 완료" 종합 글 | 현장 상주 회고, 배포 체크리스트, 트러블슈팅 모음 |
| 길이 | 3000자 이상 필수 | 자유 |

## Reference Articles (개념 정리 문서)

`reference` type은 **한 주제를 체계적으로 정리한 참고 문서**다. 대화 한 건에서 나온 글이 아니라 여러 날에 걸쳐 쌓인 개념을 구조를 잡아 정리한 문서 묶음이며, 원리 꼬리 질문(`question`)과 별개 경로다.

### 들어오는 길

| 길 | 원본 | 블로그로 옮기는 시점 |
|---|---|---|
| vault 문서 | 직접 정리한 Obsidian 노트 | 사용자 요청 시 ("vault 반영해줘") |
| archive 묶음 | 같은 주제의 archive 글 **5편 이상** | 추천 후 수락 시 |

### vault 문서 사본

- **원본은 vault**다. 블로그 사본만 고치지 않는다 — 고칠 일이 있으면 vault를 고치고 다시 맞춘다. 요청을 받으면 vault와 사본을 비교해 빠진 문서·달라진 본문만 반영한다
- **본문은 고치지 않는다.** 변환만 한다 — H1을 frontmatter `title`로 올리고, 문서 간 링크를 전체 경로 위키링크로 바꾸고(표 안은 `\|`), 일반화 규칙에 걸리는 내용이 있는지 확인한다
- **파일명·폴더는 vault 구조를 따른다.** `NNN_` 번호를 붙이지 않고, 앞 번호만 뗀다 (`0.index` → `index`, `2.glossary` → `glossary`, `0.discovery/` → `discovery/`)
- **tags**: 첫 항목 `reference`, 이어서 주제 태그와 vault 태그를 그대로 둔다 (vault 태그는 snake_case 규칙 예외)
- 새 문서를 옮기면 묶음의 색인(`index.md`)에서 닿는지 확인한다

### archive 묶음 합성

- **트리거**: 같은 주제의 archive 글이 5편 이상 모이면 "묶어서 reference 문서로 정리할까?"를 한 줄로 추천한다 (같은 주제 한 번). 자동 작성 금지
- **수락 시**: archive 글들을 주제 구조로 다시 엮어 쓴다 — 답변 나열이 아니라 정의·관계·비교표 순서로. 파일명은 `{NNN}_{영문 제목}.md`, tags 첫 항목 `reference`
- **archive 원문은 지우지 않는다.** vault에서 이미 정리하고 있는 주제는 합성하지 않고 vault 문서 경로를 쓴다
- 일반화 규칙 동일 적용, `draft: true`

### question vs reference 구분

| 구분 | `question` | `reference` |
|---|---|---|
| 출발점 | 원리·동작 방식을 파고든 꼬리 질문 | 한 주제에 쌓인 개념 정리 |
| 구조 | 의문 → 답 → 정정된 결론 | 정의·표·출처, 색인으로 엮인 문서 묶음 |
| 길이 | 짧게 (50~150줄) | 자유 |
| 수명 | 한 번 쓰면 끝 | 원본(vault)이 바뀌면 다시 맞춘다 |


## Project Completion Article (Task 완료 종합 글)

(이전 섹션 “Implementation & Project Articles”의 `project` type 케이스)

하나의 큰 task/프로젝트가 완료된 시점에, 그 동안의 질문·논의·의사결정·해결 과정을 종합한 긴 글을 작성한다. 단발성 error/debug 글과 달리, **프로젝트 단위의 회고·아키텍처 결정 기록**이다.

### 작성 트리거
다음 중 하나에 해당할 때만 작성한다. **자동 작성 금지** — 반드시 사용자 확인 후 작성한다.

- 사용자가 명시적으로 작성 요청 (예: “프로젝트 완료 글 써줘”, “지금까지 한 거 종합해서 정리해줘”)
- 사용자가 큰 task의 완료를 선언 (예: “오프라인 설치 시스템 끝났다”, “이번 기능 마무리됐다”) → 이 경우 AI는 “종합 글로 작성할까?”를 먼저 제안하고, 사용자가 수락하면 작성

진행 중에는 절대 작성하지 않는다.

### 질문 내역 추적 (Question History Tracking)
프로젝트 진행 중 발생한 질문·논의·의사결정은 **별도로 누적 기록할 필요 없다**. Q&A History Auto-Save에 의해 중앙 저장소(`~/.claude/qa-history/YYYY-MM-DD.md`)에 이미 자동 저장된다. 각 entry의 header에 `[cwd basename]` 태그가 붙어 있으므로 프로젝트 단위 필터링이 가능하다.

종합 글 작성 시 다음 절차를 따른다.
1. 사용자에게 프로젝트 시작일·종료일(또는 대략적 기간)과 프로젝트 식별자(cwd basename)를 확인
2. `~/.claude/qa-history/` 하위에서 해당 기간의 일별 파일을 모두 스캔
3. `[{project}]` 태그가 일치하는 entry만 추출
4. 시간 순으로 의사결정 흐름을 재구성
5. 일반화 규칙 적용 후 긴 글로 합성

### 작성 형식
- 저장 경로: `/Users/gimseohyeon/Desktop/dev/devlog/content/projects/{project-slug}/`
- 파일명: `{NNN}_{영문 제목}.md` (해당 폴더 내 다음 번호로 이어서)
- type: `project`
- draft: `true` (1차 비공개, 사용자 검토 필수)
- 길이: **최소 3000자 이상** (단발 글보다 훨씬 길게, 회고·트레이드오프·아키텍처 모두 포함)
- tags 첫 항목은 반드시 `project`

### 본문 구조 (권장)
1. **배경** — 왜 이 프로젝트가 시작됐는가, 어떤 문제를 풀려 했는가
2. **요구사항·제약조건** — 일반화된 형태로
3. **의사결정 과정** — 어떤 옵션이 있었고 왜 그것을 선택했는가 (트레이드오프 명시)
4. **핵심 기술 결정 사항** — 아키텍처·라이브러리·패턴 선택 이유
5. **진행 중 부딪힌 주요 문제와 해결** — 일별 history에서 추출, 시간 순으로
6. **최종 아키텍처** — Mermaid 다이어그램 권장
7. **회고** — 잘 된 점, 다음에는 다르게 할 점

### 일반화 규칙
기존 error/debug 작성 시의 일반화 규칙을 동일하게 적용한다. 프로젝트 단위 글은 회사 맥락이 가장 많이 드러나기 쉬우므로 추가로 다음을 주의한다.
- 프로젝트의 진짜 목적이 회사 비즈니스에만 의미 있는 경우, 더 추상적인 “이런 종류의 시스템”으로 변환
- 일반화가 글의 핵심 가치를 크게 훼손한다면 작성 보류 (단발 글의 판단 기준과 동일)

### 작성 제외 기준
- 회사 비밀 영역(인프라 토폴로지·계약 정보·내부 보안 정책·고객 정보)이 본질인 프로젝트
- 일반화하면 글의 핵심이 사라지는 프로젝트
- 외부 개발자가 읽었을 때 회사·서비스를 추정할 단서가 남는 경우

## Link Integrity Check (글 추가·삭제·이동 시 링크 검증)

블로그 글을 **추가·삭제·이동(archive 포함)**할 때마다 wiki link 무결성을 자동 검증한다. 이 검증을 빠뜨리면 외부 공개 후 깨진 링크가 사용자에게 노출된다.

### 작업별 체크 항목

| 작업 | 검증 내용 |
|---|---|
| **글 추가** | 새 글 안의 모든 `[[...]]` 링크가 실제 파일로 resolve되는지 |
| **글 삭제** | 삭제 대상을 참조하는 **다른 글이 있는지 먼저 검색** → 있으면 참조 측을 plain text/alias로 정리 |
| **글 이동·archive** | 이동된 글의 outgoing 링크 + 참조하던 다른 글들의 incoming 링크 양쪽 모두 검증 |
| **카테고리 재구성** | `index.md` 및 카테고리 진입 링크 모두 갱신 |

### 빠른 검색 (삭제·이동 전 사용)

```bash
# 특정 파일을 참조하는 모든 글 찾기 (FILENAME은 확장자 제외 basename)
grep -rln "\[\[FILENAME" content/ 2>/dev/null
```

### 일괄 검증 (대규모 작업 후)

`find + grep + awk` 조합으로 content/ 전체 wiki link를 추출하고, 각 target이 실제 파일로 resolve되는지 검사한다. 핵심 로직:

1. content/ 안 모든 `.md`의 full path와 basename 인덱스 생성
2. 각 글에서 `[[...]]` 추출 → alias·header 분리하여 target 추출
3. target이 full path / basename / sibling 어느 쪽으로도 resolve 안 되면 broken
4. 단, **mermaid 코드 블록 안의 `[[...]]` (sub-routine syntax)은 false positive로 제외**

### 표 안 위키링크

표(`|`로 시작하는 행) 안의 별칭 위키링크는 **`[[경로\|표시 이름]]`처럼 `|`를 이스케이프**한다. 이스케이프하지 않으면 Quartz가 `|`를 칸 구분자로 읽어 표 전체가 깨진다(행이 사라지고 `[[`가 그대로 보임). 글을 추가·변환한 뒤에는 빌드 결과에서 표 행 수와 남은 `[[`를 확인한다.

### 검증 결과 처리

- 다른 글로 대체 가능 → 대체
- 대체할 글이 없음 → **plain text 또는 alias만 남기기** ([[X|Y]] → Y)
- 같은 폴더 안 sibling은 Quartz/Obsidian이 basename 매칭으로 resolve → false positive로 분류
- archive로 옮겨진 글은 link 자체가 부적절 → link 제거 또는 plain text

### 적용 시점

글 add/delete, 폴더 archive, 카테고리 재구성, `index.md` 변경, Projects 통합 글 작성 직후 — 이런 작업이 연속될 때는 **모든 작업이 끝난 시점에 한 번** 일괄 검증.
