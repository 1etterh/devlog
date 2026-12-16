---
title: 오픈소스 NMS에 PHP가 많은 이유
type: archive
tags: [archive, nms, php, open_source, lamp, rrdtool]
draft: true
---

**NMS에 PHP가 특별히 잘 맞아서라기보다, 널리 쓰이는 제품들이 시작된 시기의 영향이 큽니다.** 개발자들이 밝힌 공식 이유를 확인한 것은 아니고, 제품의 역사와 구조를 보고 정리한 설명입니다.

## 이유

1. **2000년대 초중반에 시작했다.** 당시 무료 웹 프로그램은 리눅스 + Apache + MySQL + PHP(LAMP) 조합이 흔했습니다. Cacti(2001년), Observium(2006년 무렵)이 이때 나왔습니다.
2. **이어받은 제품이 있다.** LibreNMS는 2013년에 Observium에서 갈라져 나왔으므로, PHP를 새로 고른 것이 아니라 물려받았습니다.
3. **무거운 일은 PHP가 하지 않아도 됐다.** SNMP 조회는 net-snmp, 시계열 저장과 그래프는 RRDtool, ping은 fping 같은 C 프로그램이 맡습니다. PHP는 이것들을 실행하고 결과를 DB에 넣어 화면에 보여 주는 역할이라 속도가 크게 문제 되지 않았습니다.
4. **설치와 수정이 쉬웠다.** 서버에 파일을 올리면 바로 돌고 컴파일이 필요 없어, 네트워크 관리자가 자기 장비에 맞게 고쳐 기여하기 좋았습니다.

## 모두 PHP인 것은 아니다

화면만 PHP이고 수집은 다른 언어인 제품이 많습니다.

| 제품 | 화면 | 수집 |
|---|---|---|
| LibreNMS | PHP | PHP + 작업 분배는 Python |
| Cacti | PHP | PHP, 또는 C로 만든 수집기(spine) |
| Zabbix | PHP | C (새 에이전트는 Go) |
| Centreon | PHP 중심 | C++ |
| OpenNMS | Java | Java |
| Checkmk | Python | Python, C++ |
| Prometheus | Go | Go |

## PHP의 약점은 수집 쪽에 있다

PHP는 요청 하나를 처리하고 끝나는 방식이 기본이라, 계속 떠서 장비 수천 대를 동시에 폴링하는 일에는 잘 맞지 않습니다. Cacti가 C 수집기를 따로 두고 LibreNMS가 Python으로 작업을 나눠 주는 것도 이 부분을 보완합니다.

그래서 지금 새로 만든다면 PHP를 따라 할 이유는 크지 않습니다. 오픈소스 NMS에서 참고할 것은 언어보다 **화면과 수집기를 나눈 구조, 수집 항목을 모듈로 나눈 방식, 제조사별 장비 정의**입니다.
