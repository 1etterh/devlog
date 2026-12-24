---
title: Linux 서버에서만 난 목록 화면의 not iterable 에러 (미해결)
type: archive
tags: [archive, unresolved, nuxt, not_iterable, api_response]
draft: true
---

폐쇄망에서 개발한 Nuxt 프론트엔드가 Windows와 Windows의 도커 컨테이너에서는 정상이었는데, Linux 서버에 반영한 뒤 문제가 났다. 같은 시기의 스타일 누락([[archive/unresolved/212_partial_styles_missing_only_on_linux_server|212]])과는 원인이 다르다고 보고 따로 적는다.

- **증상**: 주로 공통 목록 컴포넌트에서 발생. API 응답은 받았음. 에러 원문은 남아 있지 않음
- **코드로 확인한 것**: 조회 결과를 `response.data?.items || []`로 받고, 화면에 그릴 때 `[...data]`로 펼친다. `items`가 `null`이거나 없으면 안전하지만, `{}`처럼 배열이 아닌 객체면 `|| []`를 통과해 `not iterable`이 난다
- **추정**: 서버에서만 `items`가 배열이 아니었음 (빈 결과를 `{}`로 응답, 백엔드 버전 차이, 페이지별 응답 변환 함수 중 하나)
- **모르는 것**: 당시 실제 응답 본문, 배포된 프론트엔드·백엔드 버전
- **확인할 것**: 같은 API의 Response 본문을 Windows와 Linux에서 비교해 `items`가 배열인지 확인
- **남은 작업**: 조회 코드에서 `Array.isArray`로 검사하고 배열이 아니면 로그 남기기 (아직 수정 안 함)

원인 미확정 (2026-12-24 기준). 상세 대화는 Q&A 이력 2026-12-24.
