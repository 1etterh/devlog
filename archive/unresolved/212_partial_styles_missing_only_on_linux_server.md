---
title: Linux 서버에서만 일부 스타일이 빠진 문제 (미해결)
type: archive
tags: [archive, unresolved, nuxt, css, build_output]
draft: true
---

폐쇄망에서 개발한 Nuxt 프론트엔드가 Windows와 Windows의 도커 컨테이너에서는 정상이었는데, Linux 서버에 반영한 뒤 문제가 났다. 같은 시기의 not iterable 에러([[archive/unresolved/211_list_items_not_iterable_only_on_linux_server|211]])와는 원인이 다르다고 보고 따로 적는다.

- **증상**: 화면 전체가 아니라 일부 스타일만 빠짐. 브라우저 콘솔 에러는 딱히 없었음
- **추정**: 네트워크 차단보다 빌드 결과 차이. 후보는 소스 전송 누락·이전 빌드 실행, 컴포넌트 이름의 대소문자 불일치(Windows에서는 가려짐), CSS 도구의 스캔 경로 누락
- **가능성이 낮은 것**: 경로 구분자(`\`와 `/`), 방화벽의 CSS 차단
- **모르는 것**: 빠진 스타일이 무엇이었는지, 서버에서 빌드했는지 빌드 결과를 옮겼는지
- **확인할 것**: 양쪽의 소스 파일 목록과 빌드된 CSS 크기 비교 → 다르면 `.nuxt`와 `.output`을 지우고 다시 빌드해 비교

원인 미확정 (2026-12-24 기준). 상세 대화는 Q&A 이력 2026-12-24.
