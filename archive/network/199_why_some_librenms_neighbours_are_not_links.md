---
title: LibreNMS 이웃 중 일부만 장비 링크로 보이는 이유
type: archive
tags: [archive, librenms, neighbour, discovery, cdp]
draft: true
---

이웃을 찾은 그 순간에 상대 장비가 LibreNMS 에 등록돼 있었느냐의 차이다. 등록된 장비와 맞으면 클릭할 수 있는 링크가 되고, 없으면 CDP/LLDP 로 받은 이름만 글자로 나온다.

상대를 찾는 일은 discovery 때만 한다. 그래서 나중에 장비를 등록해도 이미 저장된 이웃은 바로 바뀌지 않고, 그 이웃을 저장한 장비의 다음 discovery(기본 6시간마다) 때 연결된다.

예: A → B → C 순서로 등록하면

| 저장한 장비 | 상대 | 표시 |
|---|---|---|
| B | A | 링크(먼저 등록돼 있었음) |
| A | B | 이름만(A 를 조사할 때 B 가 없었음) |
| B | C | 이름만 |

같은 선인데 한쪽에서는 링크, 반대쪽에서는 이름으로 보일 수 있다.

바로 맞추려면 먼저 등록한 장비의 discovery 를 다시 돌린다: `lnms device:discover 장비`
