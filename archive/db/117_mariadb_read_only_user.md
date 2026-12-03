---
title: MariaDB 읽기 전용 사용자 생성
type: archive
tags: [archive, mariadb, mysql, user_privilege, read_only]
draft: true
---

```sql
-- 1. 사용자 생성 (접속 허용 호스트: '%' = 모든 호스트)
CREATE USER 'viewer'@'%' IDENTIFIED BY '비밀번호';

-- 2. 모든 DB의 읽기 권한
GRANT SELECT ON *.* TO 'viewer'@'%';

-- 3. 적용
FLUSH PRIVILEGES;
```

- **접속 범위**: 로컬에서만 쓸 거면 `'%'` 대신 `'localhost'`로 바꾼다. 특정 대역만 허용하려면 `'192.168.0.%'`처럼 적는다.
- **뷰 정의도 봐야 하면**: `GRANT SELECT, SHOW VIEW ON *.* TO 'viewer'@'%';`
- **확인**: `SHOW GRANTS FOR 'viewer'@'%';`
- **`FLUSH PRIVILEGES`**: `GRANT`로 준 권한은 바로 적용되므로 사실 없어도 된다. 넣어도 문제는 없다.

`*.*`로 권한을 주면 `mysql` 시스템 DB도 읽을 수 있다. 이 DB에는 사용자 계정 정보가 들어 있다. 이게 싫으면 필요한 DB마다 `GRANT SELECT ON db명.* TO 'viewer'@'%';`로 따로 준다.
