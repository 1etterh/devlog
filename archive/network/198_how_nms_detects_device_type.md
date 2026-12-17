---
title: NMS는 장비 종류를 어떻게 알아내는가
type: archive
tags: [archive, snmp, sys_object_id, sys_descr, librenms, os_detection]
draft: true
---

장비가 SNMP 로 자기소개를 해 주기 때문이다. SNMP 가 되는 장비는 대부분 아래 두 값을 준다.

| 값 | 뜻 | Cisco 라우터 | Mac |
|---|---|---|---|
| sysDescr | 장비 설명 글 | Cisco IOS Software, IOSv Software … | Darwin Kernel Version … |
| sysObjectID | 제조사가 정한 모델 번호 | 1.3.6.1.4.1.9.1.1041 | 1.3.6.1.4.1.8072.3.2.255 |

sysObjectID 에서 1.3.6.1.4.1 다음 숫자가 회사 번호다. 9 는 Cisco, 8072 는 net-snmp(Mac · 리눅스에서 쓰는 SNMP 프로그램)다.

LibreNMS 는 OS 마다 규칙 파일을 800개 넘게 갖고 있고, 두 값을 규칙과 맞춰 본다.

- 설명에 `Cisco IOS Software` 가 있으면 OS 는 ios, 유형은 network
- 설명에 `Darwin Kernel Version` 이 있으면 OS 는 macosx, 유형은 server

유형(network · server)은 장비가 알려 준 것이 아니라 규칙 파일에 OS 별로 적힌 기본값이다.

한계:

- 규칙에 없는 장비는 generic 으로 나온다
- 같은 OS 를 쓰는 라우터와 스위치는 유형이 똑같이 network 로 나온다
- SNMP 없이 ping 으로만 추가한 장비는 종류를 알 수 없다
- 가상 장비는 흉내 내는 모델 번호를 주므로 실제 하드웨어와 다를 수 있다
