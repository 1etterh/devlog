---
title: Claude, Gemini, GPT 차이
type: archive
tags: [archive, llm, model_comparison, claude, gemini, gpt]
draft: true
---

세 가지 모두 트랜스포머 기반 대형 언어 모델(LLM)이라 기본 원리는 같습니다. 차이는 **만든 회사의 방향, 강점 분야, 생태계**에서 납니다.

## 한눈에 비교

| 구분 | Claude | Gemini | GPT |
|---|---|---|---|
| 만든 곳 | Anthropic | Google (DeepMind) | OpenAI |
| 출발점 | 안전성·정렬 연구 회사 | 검색·광고·클라우드 회사의 AI | 범용 AI 연구소 → ChatGPT 대중화 |
| 대표 서비스 | claude.ai, Claude Code | Gemini 앱, Google Workspace·Android 내장 | ChatGPT, Copilot(MS 제휴) |
| 강점으로 꼽히는 분야 | 코딩·에이전트 작업, 긴 문서 읽기, 지시 준수, 글쓰기 | 멀티모달(영상·음성·이미지), 매우 긴 컨텍스트, Google 서비스·검색 연동 | 범용성, 이미지 생성·음성 대화 등 기능 폭, 큰 사용자 생태계 |
| 생태계 | API, AWS Bedrock, Google Vertex AI | Google Cloud, Workspace, Android | Azure, MS 제품군, GPT 스토어 |
| 성격(체감) | 신중하고 길게 설명, 거절 기준이 비교적 명확 | Google 정보와 연결된 최신 정보 답변 | 기능이 많고 대중적, 대화가 매끄러움 |

## 차이가 생기는 이유

```mermaid
flowchart LR
    A[같은 토대: 트랜스포머 LLM] --> B[학습 데이터 구성]
    A --> C[사후 학습: RLHF·헌법적 AI 등]
    A --> D[붙어 있는 도구·서비스]
    B --> E[분야별 강점 차이]
    C --> F[말투·거절 기준·지시 준수 차이]
    D --> G[생태계·연동 차이]
```

- **학습 데이터**: 무엇을 얼마나 학습했는지에 따라 코딩·다국어·멀티모달 강점이 달라진다
- **사후 학습(정렬)**: Anthropic은 원칙 목록을 기준으로 모델을 다듬는 Constitutional AI, OpenAI는 RLHF 중심으로 알려져 있다 → 말투·거절 방식 차이
- **제품 결합**: 모델 자체보다 "어디에 붙어 있나"가 체감 차이를 크게 만든다 (Gemini ↔ Gmail·Docs, GPT ↔ MS Office, Claude ↔ 개발 도구·IDE)

## 모델 등급 구성 (세 회사 모두 비슷한 구조)

| 등급 | Claude | 역할 |
|---|---|---|
| 최상위 | Opus | 어려운 추론·긴 작업, 비싸고 느림 |
| 중간 | Sonnet | 성능·속도·가격 균형, 기본 선택 |
| 경량 | Haiku | 빠르고 저렴, 분류·요약 같은 단순 대량 작업 |

Gemini(Pro / Flash 등), GPT(상위 모델 / mini 등)도 같은 식으로 "크고 똑똑한 모델 ↔ 작고 빠른 모델"을 나눠 판다.

## 고를 때 기준

- **코딩·에이전트 자동화** → Claude가 자주 선택됨 (단, 벤치마크 순위는 몇 달 단위로 뒤바뀐다)
- **Google Workspace를 쓰거나 영상·음성 입력이 많음** → Gemini
- **이미지 생성·음성 대화 등 기능 한곳에 모아 쓰기** → ChatGPT
- **회사 클라우드에 맞추기** → AWS면 Claude(Bedrock), GCP면 Gemini(또는 Vertex의 Claude), Azure면 GPT

## 주의

- "어느 모델이 최고"는 고정된 답이 없다. 세 회사가 수개월마다 새 버전을 내며 분야별 순위가 계속 바뀐다
- 결국 **내 작업으로 직접 같은 질문을 넣어 비교**하는 것이 가장 정확하다
