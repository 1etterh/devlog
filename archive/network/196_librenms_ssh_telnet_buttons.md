---
title: LibreNMS의 SSH · Telnet 버튼은 실제로 접속하는가
type: archive
tags: [archive, librenms, ssh, telnet]
draft: true
---

실제 접속은 되지만 LibreNMS 가 접속하는 것은 아니다. 버튼은 `ssh://장비주소`, `telnet://장비주소` 링크일 뿐이고, 누르면 내 PC 의 터미널 프로그램이 열려 내 PC 에서 장비로 바로 접속한다.

| | SNMP 수집 | SSH · Telnet 버튼 |
|---|---|---|
| 접속하는 쪽 | LibreNMS 서버 | 내 PC |
| 필요한 것 | 서버 → 장비 통신 | 내 PC → 장비 통신, 터미널 프로그램 |
| 인증 | LibreNMS 에 저장한 community 등 | 접속할 때 장비 계정을 직접 입력 |

그래서 LibreNMS 에서 수집이 잘 되는 장비라도 버튼은 안 될 수 있다.

브라우저 안에서 터미널을 쓰려면 GateOne 같은 웹 터미널 서버를 따로 세우고 주소를 설정해야 한다. 이때는 버튼이 그 서버로 연결된다.

Telnet 은 비밀번호까지 암호화 없이 보내므로 SSH 를 쓰는 것이 좋다.
