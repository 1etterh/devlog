---
title: "개발 환경 반입 체크리스트"
type: log
tags: [log, airgapped, offline_deployment, dev_environment, checklist, docker, mariadb]
draft: false
---

## 반입 전 점검표

반입 직전에 한 줄씩 지우며 점검한다. 항목별 이유와 명령어는 아래 본문에 있다.

### 가장 먼저 (없으면 일이 멈춤)

- [ ] 공식 문서 `git clone --depth 1` (프레임워크·라이브러리별)
- [ ] Docker 기본 이미지 `docker save` (node, OpenJDK, mariadb, ubuntu)
- [ ] 패키지 미러 (Verdaccio 또는 Nexus) + 패키지 캐시
- [ ] 서버 OS용 git 설치 패키지 (deb/rpm 또는 정적 바이너리)

### 설치 파일 (OS·CPU 아키텍처별)

- [ ] 대상 PC·서버의 OS와 아키텍처 확인 (x64 / arm64)
- [ ] Obsidian
- [ ] IntelliJ IDEA / WebStorm / DataGrip
- [ ] DataGrip JDBC 드라이버 jar
- [ ] Git (개발 PC)
- [ ] 7z
- [ ] Node 24 LTS
- [ ] pnpm standalone 바이너리
- [ ] OpenJDK (프로젝트 메이저 버전)
- [ ] Docker Desktop / 서버용 Docker Engine 패키지 (deb/rpm)
- [ ] GitButler

### 도구 설정과 플러그인

#### Obsidian
- [ ] `.obsidian/plugins/` 폴더 통째로
- [ ] `community-plugins.json` (활성화 목록)
- [ ] excalidraw 스크립트 폴더
- [ ] terminal 플러그인용 Python 3 + 필요한 패키지 wheel

#### VSCode
- [ ] sftp / rsync / ssh 확장 `.vsix`
- [ ] db / docker 확장 `.vsix`
- [ ] 첫 실행 때 내려받는 확장은 인터넷 PC에서 한 번 실행 후 `~/.vscode/extensions/` 복사
- [ ] `settings.json`
- [ ] `keybindings.json`

#### IntelliJ
- [ ] Code Style 스킴 XML export
- [ ] Maven `settings.xml` (내부 Nexus 주소로 수정)
- [ ] Keymap / IDE 설정 export
- [ ] MyBatis XML의 SQL language injection 설정
- [ ] 플러그인 `.zip`

### Docker

- [ ] `latest` 대신 명시적인 버전 태그로 pull
- [ ] `--platform linux/amd64` 등 서버 아키텍처 지정
- [ ] 이미지에 Dockerfile을 함께 넣기 (`/build-info/Dockerfile`, `LABEL`)
- [ ] `docker save | gzip`으로 압축 저장

### 문서와 명령어 치트시트

- [ ] Regex 검색 (`grep -rnE`, `rg`)
- [ ] sftp (`put` / `get` / `-r`)
- [ ] ssh (키 등록, `~/.ssh/config`, `-L` 포트 포워딩)
- [ ] 압축 (`tar`, `split`, 7z 분할 압축)
- [ ] bash (리다이렉트, heredoc, history expansion)
- [ ] 환경변수 (`export`, `~/.bashrc`, Windows `setx`)
- [ ] 안 쓰는 파일 찾기 (`find -atime`)
- [ ] git merge 공백 무시 (`-X ignore-space-change`)
- [ ] HTTP 요청 파일 문법 (IntelliJ `.http` — `###`, `{{변수}}`, env 파일, 응답 핸들러)

### DB

- [ ] 스키마 덤프 (`--no-data`, 프로시저·트리거·이벤트 포함)
- [ ] 사용자 계정 덤프 (`--system=users`)
- [ ] import 순서 메모 (사용자 → 스키마)
- [ ] 원본·대상 MariaDB 버전 확인 (collation 차이)

### 반입 직전

- [ ] "처음 실행할 때 뭔가 내려받는" 도구는 인터넷 PC에서 한 번 실행해 봤는가
- [ ] 반입 가능한 매체 종류 확인 (CD-R / DVD-R / RW)
- [ ] 한 번 쓰기 매체라면 이 목록을 다시 한 번 훑고 굽기

---

## 왜 이 목록이 필요한가

폐쇄망에 들어가면 "그때 받아올걸" 하는 순간이 반드시 온다. 플러그인 하나, JDBC 드라이버 하나, 명령어 옵션 하나가 없어서 작업이 멈춘다. 인터넷이 안 되니 마켓플레이스·패키지 레지스트리·공식 문서 사이트 모두 쓸 수 없다.

그래서 반입 전에 챙길 것을 네 묶음으로 정리했다.

| 묶음 | 내용 | 핵심 원칙 |
|---|---|---|
| **In** (도구 설정) | 에디터·IDE 플러그인, 설정 파일, 단축키, Docker 기본 이미지·레지스트리 | 설정은 **파일로 export** 해서 가져간다 |
| **Exe** (설치 파일) | IDE, Git, 런타임, Docker Desktop 등 | **대상 PC의 OS·CPU 아키텍처별로** 가져간다 |
| **Docs** (문서) | 공식 문서 clone, 자주 쓰는 명령어 치트시트 | 검색이 안 되니 **로컬에서 열람 가능한 형태로** |
| **DB 덤프** | 스키마·사용자 계정 export/import | 명령어를 **검증된 형태로** 들고 간다 |

> 실제로 몇 달 상주해 보니, 이 중 **없으면 일이 멈추는** 것은 세 가지였다. **공식 문서**, **Docker 기본 이미지**, **패키지 미러**. 나머지는 없으면 불편한 정도다. 시간이 부족하면 이 셋부터 챙긴다.

```mermaid
flowchart LR
    subgraph Online["인터넷 PC (준비)"]
        A1[플러그인·설정 export]
        A2[설치 파일 다운로드<br/>OS별]
        A3[Docker 이미지 pull + save]
        A4[공식 문서 git clone]
        A5[DB dump]
    end
    M[(반입 매체)]
    subgraph Air["폐쇄망"]
        B1[개발 PC<br/>IDE·에디터 복원]
        B2[서버 PC<br/>docker load]
        B3[패키지 미러<br/>Verdaccio / Nexus]
        B4[Obsidian으로<br/>문서 열람]
        B5[DB import]
    end
    A1 & A2 & A4 --> M
    A3 & A5 --> M
    M --> B1 & B2 & B3 & B4 & B5
    B3 -. npm/maven 패키지 .-> B1
```

---

## 1. In — 도구와 설정

### Obsidian

폐쇄망에서는 커뮤니티 플러그인 스토어에 접속할 수 없다. 인터넷 PC에서 설치를 끝낸 뒤 **vault의 `.obsidian/plugins/` 폴더를 통째로 복사**하는 방식으로 가져간다. `community-plugins.json`(활성화 목록)도 함께 복사해야 플러그인이 켜진 상태로 열린다.

| 플러그인 | 용도 | 비고 |
|---|---|---|
| git | vault 버전 관리 | 폐쇄망 내부 git 서버가 있으면 그대로 사용 |
| excalidraw | 다이어그램 | ⚠️ 자동 정렬 스크립트가 실행되지 않음 (미해결) |
| calendar | 데일리 노트 | |
| terminal | Obsidian 내 터미널 | ⚠️ `error spawning ... python3` 에러 (미해결, 아래 참고) |
| dataview | 노트 쿼리 | |
| excel-to-markdown | 엑셀 표 붙여넣기 변환 | |
| omnisearch | 전문 검색 | 공식 문서 clone과 같이 쓰면 오프라인 검색 엔진 역할 |
| pdf-plus | PDF 주석 | |

**미해결 이슈 메모**

- **excalidraw 자동 정렬 스크립트**: Excalidraw 스크립트는 보통 스크립트 라이브러리에서 내려받아 vault 안의 스크립트 폴더에 `.md` 파일로 저장된다. 플러그인만 복사하고 이 스크립트 파일이 빠졌거나, 플러그인 설정의 스크립트 폴더 경로가 바뀐 경우를 먼저 확인할 것.
- **terminal 플러그인 `error spawning python3`**: 추정 원인은 두 가지다.
  1. macOS·Linux에서 이 플러그인의 내장 터미널은 pty를 다루려고 **Python 3를 보조 프로세스로 띄운다**. 대상 PC에 Python이 없거나, 필요한 Python 패키지(예: `psutil`)가 설치돼 있지 않으면 실행에 실패한다. 폐쇄망이라 `pip install`도 안 되니 wheel을 미리 받아가야 한다.
  2. GUI로 실행한 앱은 **셸의 PATH를 물려받지 않는다**. 터미널에서는 `python3`가 잡혀도 Obsidian에서는 못 찾을 수 있으니, 플러그인 설정에 Python 실행 파일을 절대 경로로 지정해 본다.

### VSCode

| 항목 | 가져가는 방법 |
|---|---|
| sftp / rsync / ssh 확장 | 마켓플레이스에서 `.vsix`를 받아 `code --install-extension xxx.vsix`로 설치 |
| db / docker 확장 | 동일 (`.vsix`) |
| `settings.json` | 사용자 설정 폴더에서 복사 |
| 단축키 | `keybindings.json` 복사 |

확장 중에는 처음 실행할 때 언어 서버 같은 바이너리를 내려받는 것이 있다. 이런 확장은 **인터넷 PC에서 한 번 실행해 본 뒤** 확장 폴더(`~/.vscode/extensions/`)를 통째로 복사하는 편이 확실하다.

### IntelliJ

| 항목 | 메모 |
|---|---|
| 코드 스타일 | Code Style 스킴을 XML로 export → 폐쇄망에서 import |
| `settings.xml` | Maven 미러 설정. 폐쇄망의 Nexus 주소를 바라보게 수정해서 가져간다 |
| 단축키 | Keymap export, 또는 `File > Manage IDE Settings > Export Settings`로 한 번에 |
| SQL 스타일 → MyBatis XML | SQL 코드 스타일을 MyBatis mapper XML 안의 SQL에도 적용되게 설정 (language injection) |
| 플러그인 | 마켓플레이스에서 `.zip`을 받아 `Install Plugin from Disk` |

### Docker

| 항목 | 메모 |
|---|---|
| Docker Desktop | 설치 파일은 Exe 묶음에 포함 |
| 기본 이미지 | node, java(OpenJDK), ubuntu, mariadb |
| 패키지 미러 | **Verdaccio** — 폐쇄망 PC끼리 npm/pnpm 패키지를 공유하는 경량 레지스트리 |
| 범용 저장소 | **Nexus** — Maven·npm·Docker 등 여러 포맷을 한 서버에서 호스팅 |

**기본 이미지가 필요한 순간**

- **새 이미지를 만들 때**: `FROM`에 쓸 베이스 이미지가 내부에 없으면 빌드 자체가 안 된다.
- **반영 전 테스트할 때**: 운영에 올리기 전에 같은 구성을 로컬에서 띄워 봐야 한다.

인터넷이 되면 `docker pull` 한 줄이면 되는 일이다. 폐쇄망에서는 `docker save`로 저장한 tar가 없으면 그 자리에서 막힌다. 버전 태그를 명시하고, 서버의 CPU 아키텍처(amd64 등)에 맞춰 받아간다. 방법은 아래 "이미지를 버전별로 저장·복원" 참고.

**store 압축 반입 vs 패키지 미러**

상주 전에는 pnpm store를 통째로 압축해 가져가는 방식을 택했다. 정해진 프로젝트를 설치하는 데는 충분했지만, 상주 중에 계속 개발하려니 한계가 분명했다.

| | store 압축 반입 | 패키지 미러 (Verdaccio / Nexus) |
|---|---|---|
| 준비 | 프로젝트별로 store를 만들어 압축 | 미러 서버 + 패키지 캐시를 반입 |
| 의존성 추가 | ❌ 새 패키지를 넣으려면 다시 반입해야 함 | ✅ 캐시에 있으면 바로 설치 |
| 여러 PC 공유 | 매번 압축 파일을 복사 | 레지스트리 주소만 맞추면 됨 |
| OS별 바이너리 | 준비할 때 대상 OS를 빠뜨리면 누락 | 같은 문제는 있지만 관리 지점이 한 곳 |
| 적합한 경우 | 고정된 프로젝트 1회 설치 | 내부에서 계속 개발하는 경우 |

store를 만든 OS와 대상 OS가 달라서 native 바이너리가 빠지거나, 빌드할 때 외부 폰트 서버로 요청을 보내는 문제는 **"한 번 담아서 가져가는"** 방식에서 특히 치명적이다. 내부에서 개발이 계속되는 상주라면 처음부터 미러를 구성해 가는 쪽이 맞다.

**Verdaccio vs Nexus**

| | Verdaccio | Nexus Repository |
|---|---|---|
| 지원 포맷 | npm 계열 (npm, pnpm, yarn) | Maven, npm, Docker, PyPI 등 다수 |
| 무게 | 가볍다 (Node 앱 하나) | 무겁다 (JVM, 메모리 넉넉히 필요) |
| 적합한 경우 | 프론트엔드 패키지만 공유 | 백엔드 의존성·이미지까지 한 곳에 |

pnpm은 레지스트리만 바꿔주면 된다.

```bash
pnpm config set registry http://<미러 주소>:4873/
```

**이미지를 구울 때는 Dockerfile도 이미지 안에 넣는다**

폐쇄망으로 이미지 tar만 들고 가면, 몇 달 뒤 "이거 뭘로 만들었더라?"를 알아낼 방법이 거의 없다. `docker history`는 레이어 명령을 일부 보여주지만 `COPY`한 원본 파일이나 빌드 인자는 남지 않는다.

```dockerfile
FROM node:24-slim
# ...
COPY Dockerfile /build-info/Dockerfile
LABEL org.opencontainers.image.version="1.2.0"
```

나중에 꺼내 보기:

```bash
docker run --rm <이미지> cat /build-info/Dockerfile
docker inspect --format '{{json .Config.Labels}}' <이미지>
```

**이미지를 버전별로 저장·복원**

```bash
# 대상 서버의 아키텍처로 명시해서 pull (Apple Silicon에서 받을 때 특히 중요)
docker pull --platform linux/amd64 mariadb:11.4

# 태그를 파일명에 넣어 저장 (압축)
docker save mariadb:11.4 | gzip > mariadb_11.4.tar.gz

# 여러 이미지를 한 파일로
docker save -o base_images.tar node:24-slim eclipse-temurin:21-jre mariadb:11.4

# 폐쇄망에서 복원 (gzip 파일도 그대로 load 가능)
docker load -i mariadb_11.4.tar.gz
```

> `latest` 태그로 저장하면 나중에 어떤 버전이었는지 알 수 없다. **항상 명시적인 버전 태그**로 pull·save 한다.

---

## 2. Exe — 설치 파일

> 운영체제별로 가져가야 한다. 서버 PC와 개발용 PC의 OS·CPU 아키텍처(x64 / arm64)가 다르면 **양쪽 다** 챙긴다.

| 도구 | 메모 |
|---|---|
| Obsidian | |
| IntelliJ IDEA, WebStorm, DataGrip | 플러그인 `.zip` + **DataGrip JDBC 드라이버**도 따로. DataGrip은 처음 연결할 때 드라이버를 내려받으므로, 폐쇄망에서는 드라이버 jar를 직접 지정해야 한다 |
| Git (개발 PC) | |
| Git (서버) | 서버 OS용 설치 패키지(deb/rpm) 또는 정적 바이너리. 반영 디렉토리에서 `git init` 후 반영할 때마다 커밋만 해도 롤백 지점이 생긴다. 안 가져갔다가 고생한 이야기는 [[010_airgapped_onsite_retrospective\|상주 회고]] 참고 |
| 7z | 대용량 분할 압축용 |
| Node 24 | LTS 버전으로 |
| pnpm | standalone 바이너리 권장. corepack으로 쓰려면 pnpm을 미리 캐시해 둬야 한다 |
| OpenJDK | 프로젝트가 쓰는 메이저 버전에 맞춰서 |
| Docker Desktop | 서버가 Linux면 Docker Engine 설치 패키지(deb/rpm)를 따로 |
| GitButler | |

---

## 3. Docs — 문서와 명령어 치트시트

### 공식 문서 clone

대부분의 오픈소스 공식 문서는 GitHub 저장소에 **Markdown으로** 관리된다. 용량도 크지 않다. `git clone --depth 1`로 받아 Obsidian vault 안에 두면, omnisearch로 오프라인 검색까지 된다. 상주해 보니 **가장 가성비가 좋은 준비물**이었다.

### 명령어 치트시트

| 주제 | 꼭 적어갈 것 |
|---|---|
| Regex 검색 | `grep -rnE '패턴' .`, `rg` 사용법 |
| sftp | `put` / `get` / `-r` 재귀 전송 |
| ssh | 키 생성·등록, `~/.ssh/config`, 포트 포워딩 (`-L`) |
| 압축 | `tar -czf`, `tar -xzf`, `split`, 7z 분할 압축 (`-v1g`) |
| bash | 리다이렉트, heredoc, history expansion(`!`) 주의 |
| 환경변수 | `export`, `~/.bashrc` / `~/.zshrc`, Windows `setx` |
| 안 쓰는 파일 찾기 | 아래 참고 |
| MariaDB dump | 아래 4장 |
| git merge 공백 무시 | 아래 참고 |
| HTTP 요청 파일 (`.http`) | 아래 참고 |

**안 쓰는 파일 찾기 — 접근 시각(atime)**

```bash
stat <파일명>                        # Access 시각 확인
find . -type f -atime +90           # 90일 넘게 안 읽힌 파일
```

단, atime은 마운트 옵션(`noatime`, `relatime`)에 따라 **갱신되지 않거나 대략적으로만** 갱신된다. "안 쓴다"는 판단의 참고치로만 쓰고, 지우기 전에는 수정 시각(`-mtime`)도 함께 본다.

**git merge 시 들여쓰기·공백 정렬 차이 무시**

내용은 같은데 들여쓰기나 정렬(공백)만 달라서 충돌이 나는 경우:

```bash
git merge -X ignore-space-change <브랜치>   # 공백 개수 차이 무시
git merge -X ignore-all-space <브랜치>      # 공백 유무 자체를 무시
git merge -X renormalize <브랜치>           # 줄바꿈(CRLF/LF) 정규화 후 비교
```

줄의 **순서**가 바뀐 경우(예: import 정렬)를 같은 내용으로 봐주는 옵션은 git에 없다. 이건 포매터를 양쪽에 똑같이 적용한 뒤 머지하는 수밖에 없다.

**HTTP 요청 파일 (`.http`) — IntelliJ HTTP Client**

폐쇄망에서는 로그인·클라우드 동기화가 필요한 API 도구를 쓰기 어렵다. IntelliJ(Ultimate·WebStorm 등)의 HTTP Client는 **요청을 텍스트 파일(`api.http`)로 저장**하고 에디터에서 바로 실행하므로, 계정도 인터넷도 필요 없고 git으로 함께 관리할 수 있다. 문서 검색이 안 되니 문법을 적어 간다.

```http
### 요청 구분은 ###, 뒤의 글자는 요청 이름
GET {{host}}/v1/users?page=1&size=20
Accept: application/json
Authorization: Bearer {{token}}

### POST — 헤더 다음 빈 줄 하나, 그 아래가 본문
POST {{host}}/v1/auth/login
Content-Type: application/json

{
  "id": "admin",
  "password": "{{password}}"
}

> {%
  // 응답 핸들러: 받은 토큰을 전역 변수에 저장 → 아래 요청들이 {{token}}으로 사용
  client.global.set("token", response.body.accessToken);
  client.test("로그인 성공", () => client.assert(response.status === 200));
%}

### PUT / DELETE / PATCH도 같은 형식
PUT {{host}}/v1/users/{{userId}}
Content-Type: application/json

{ "name": "변경", "requestId": "{{$uuid}}" }

###
DELETE {{host}}/v1/users/{{userId}}

### 쿼리 파라미터가 길면 다음 줄로 나눠도 된다 (들여쓰기)
GET {{host}}/v1/events
    ?from=2026-01-01
    &to=2026-01-31

### 본문을 파일에서 읽기(<), 응답을 파일로 저장(>>, 덮어쓰기는 >>!)
POST {{host}}/v1/import
Content-Type: application/json

< ./data/import.json

>> ./out/import-result.json

### 파일 업로드 (multipart)
POST {{host}}/v1/files
Content-Type: multipart/form-data; boundary=Boundary

--Boundary
Content-Disposition: form-data; name="title"

설명
--Boundary
Content-Disposition: form-data; name="file"; filename="a.png"
Content-Type: image/png

< ./data/a.png
--Boundary--
```

| 문법 | 의미 |
|---|---|
| `###` | 요청 구분 (뒤 글자는 이름). 실행 단위가 된다 |
| `METHOD URL` → 헤더 → 빈 줄 → 본문 | 요청 한 건의 구조. 빈 줄이 없으면 본문을 헤더로 읽는다 |
| `{{변수}}` | env 파일 · 파일 내 변수 · `client.global` 값 치환 |
| `@host = https://...` | 파일 안에서 변수 선언 (최근 버전) |
| `{{$uuid}}`, `{{$timestamp}}` | 내장 동적 변수 |
| `> {% ... %}` | 응답 핸들러 (JavaScript). `response.body` · `response.status` · `response.headers` |
| `< ./파일` | 본문을 파일에서 읽음 |
| `>> ./파일` | 응답을 파일로 저장 (`>>!`은 덮어쓰기) |
| `# @no-redirect`, `# @no-cookie-jar` | 요청 위에 붙이는 옵션 주석 |

환경별 값은 같은 폴더의 env 파일에 둔다. 비밀번호는 `http-client.private.env.json`에 두고 git에서 뺀다.

```json
// http-client.env.json — 실행할 때 오른쪽 위에서 환경 선택
{
  "dev":  { "host": "https://localhost:8080" },
  "prod": {
    "host": "https://<서버 주소>",
    "SSLConfiguration": { "verifyHostCertificate": false }
  }
}
```

```json
// http-client.private.env.json — git ignore
{
  "dev": { "password": "..." }
}
```

- 폐쇄망 서버는 **자체 서명 인증서**인 경우가 많다. 위의 `SSLConfiguration.verifyHostCertificate: false`가 없으면 HTTPS 요청이 인증서 오류로 실패한다.
- 누가 건넨 `curl` 명령을 `.http` 파일에 붙여 넣으면 IntelliJ가 이 형식으로 바꿔 준다. 반대로 요청 옆 메뉴에서 cURL로 복사할 수도 있다.
- VSCode의 **REST Client** 확장(`.vsix`)도 `###` · `{{변수}}` · 본문 형식이 거의 같다. 다만 응답 핸들러(`> {% %}`)는 없고, 대신 `# @name login`으로 이름을 붙인 뒤 `{{login.response.body.$.accessToken}}`처럼 앞 응답을 꺼내 쓴다. 환경 값은 `settings.json`의 `rest-client.environmentVariables`에 둔다.

---

## 4. MariaDB Dump

DB 컨테이너 이름이 `mariadb`라고 가정한다. 비밀번호는 명령어에 직접 쓰면 셸 history에 남으므로, 실제로는 `-p`만 주고 프롬프트로 입력하는 편이 안전하다. (`docker exec -i`로 덤프 파일을 stdin에 흘려보낼 때는 프롬프트를 쓸 수 없으니 환경변수 등으로 대체한다.)

컨테이너에 root 비밀번호 환경 변수가 있으면 그것을 컨테이너 안에서 읽게 할 수 있다. 호스트의 명령어에 비밀번호가 나타나지 않는다.

```bash
docker exec -i mariadb sh -c 'mariadb-dump -uroot -p"$MARIADB_ROOT_PASSWORD" --no-data --all-databases --ignore-database=mysql' > ./db.sql
```

### Export

```bash
# 스키마 (데이터 제외) — 프로시저·트리거·이벤트 포함
docker exec -i mariadb mariadb-dump -uroot -p'<password>' \
  --all-databases --ignore-database=mysql \
  --single-transaction --events --routines --triggers \
  --skip-add-drop-table --no-data > ./db.sql
echo "exit=$?"; tail -n 1 ./db.sql     # exit=0, "-- Dump completed on ..."

# 사용자 계정·권한
docker exec -i mariadb mariadb-dump -uroot -p'<password>' \
  --system=users > ./users.sql
echo "exit=$?"; tail -n 1 ./users.sql

# 반입 전후로 파일이 같은지 비교
sha256sum db.sql users.sql
```

| 옵션 | 의미 |
|---|---|
| `--all-databases --ignore-database=mysql` | 전체 DB를 뜨되 시스템 DB(`mysql`)는 제외. `information_schema`·`performance_schema`·`sys`는 원래 덤프에 들어가지 않으므로 따로 뺄 것은 `mysql`뿐이다 |
| `--single-transaction` | InnoDB를 락 없이 일관된 스냅샷으로 덤프 |
| `--events --routines --triggers` | 이벤트·프로시저·함수·트리거까지 포함 (기본값으로 빠지는 것들) |
| `--no-data` | **스키마만**. 데이터까지 가져가려면 이 옵션을 뺀다 |
| `--skip-add-drop-table` | `CREATE TABLE` 앞의 `DROP TABLE IF EXISTS`를 빼고 뜬다 (아래 참고) |
| `--system=users` | 사용자 계정·권한을 `CREATE USER` / `GRANT` 문으로 덤프 (MariaDB 10.11+의 `mariadb-dump`에서 지원) |

> `mysql` DB를 통째로 옮기면 버전 간 시스템 테이블 구조 차이로 깨질 수 있다. 그래서 시스템 DB는 제외하고, 계정은 `--system=users`로 **SQL 문 형태로** 따로 뜨는 것이다.

**덤프가 온전한지 확인** (MariaDB 11.4에서 확인한 동작)

| 확인 | 이유 |
|---|---|
| 종료 코드가 0인지 | 비밀번호가 틀리면 0바이트 파일이, 원본에 깨진 view가 있으면 **중간에서 잘린 파일**이 남는다. 둘 다 종료 코드는 2다 |
| 마지막 줄이 `-- Dump completed on ...`인지 | 잘린 파일에는 이 줄이 없다. 파일만 넘겨받았을 때 확인할 수 있는 유일한 표시다 |
| `2>&1`을 붙이지 않았는지 | 붙이면 에러 메시지가 SQL 파일 안에 섞여 들어간다 |
| `-it`가 아니라 `-i`인지 | `-t`를 붙이면 줄 끝마다 `\r`이 붙은 파일이 나온다 |

**`--skip-add-drop-table`을 넣는 이유**

기본 덤프는 테이블마다 `DROP TABLE IF EXISTS` → `CREATE TABLE`이다. 스키마만 뜬 파일을 **데이터가 있는 서버**에 넣으면 에러 없이 끝나고(종료 코드 0) 테이블이 전부 비워진다. 이 옵션으로 뜨면 같은 상황에서 `ERROR 1050 Table already exists`로 멈추고 데이터는 남는다.

- 대신 이미 테이블이 있는 서버에는 다시 넣을 수 없다. 빈 서버(새 컨테이너·새 볼륨)에 넣는 것을 전제로 한다.
- view는 이 옵션과 무관하게 `DROP VIEW IF EXISTS`가 들어간다.

**`--insert-ignore`는 뺐다.** `--no-data`나 `--system=users`와 함께 쓰면 덤프 결과가 한 글자도 달라지지 않는다. 데이터까지 뜰 때만 의미가 있고, 그때는 중복 키 행을 에러 없이 건너뛰므로 빠진 행을 알 수 없게 된다.

### Import

```bash
# 1) 사용자 먼저 — 이미 있는 계정이 있어도 계속 진행하도록 -f
docker exec -i mariadb mariadb -uroot -p'<password>' -f < ./users.sql

# 2) 스키마
docker exec -i mariadb mariadb -uroot -p'<password>' < ./db.sql
```

- **순서**: 사용자 → DB. 프로시저·뷰의 `DEFINER`로 지정된 계정이 먼저 있어야 경고나 실행 오류가 줄어든다.
- `-f`(`--force`): 에러가 나도 다음 문장을 계속 실행한다. `root` 같은 기존 계정의 `CREATE USER` 충돌을 넘기기 위해 users 쪽에만 쓴다.
- 파일 리다이렉트(`<`)를 쓰므로 `-it`가 아니라 **`-i`만** 준다. TTY를 붙이면 입력이 깨진다.
- **`users.sql`은 대상 서버의 root 비밀번호를 원본의 것으로 바꾼다.** 파일에 `root` 계정의 `GRANT ... IDENTIFIED BY PASSWORD`가 들어 있기 때문이다. import 뒤에는 원본의 root 비밀번호로 접속해야 한다. 원하지 않으면 넣기 전에 파일에서 `root` 줄을 지운다.
- 원본과 대상의 MariaDB 버전이 다르면 collation 에러가 날 수 있다. → 덤프의 collation을 `sed`로 `utf8mb4_unicode_ci`에 맞춰 치환하면 복원된다.
- 대상의 버전이 많이 낮으면 첫 줄에서 `ERROR at line 1: Unknown command '\-'`로 멈춘다(11.4 덤프를 10.6.16에 넣을 때 확인). 덤프 첫 줄의 `/*M!999999\- enable the sandbox mode */`를 옛 클라이언트가 읽지 못하는 것이다. → `tail -n +2 db.sql > db2.sql`로 첫 줄을 지우고 넣는다.

---

## 정리

- 인터넷이 하던 일을 파일로 바꿔 가져간다: 플러그인 스토어 → 플러그인 폴더, 패키지 레지스트리 → Verdaccio/Nexus, 공식 문서 사이트 → git clone, 검색 엔진 → omnisearch.
- 가장 자주 빠뜨리는 건 **"처음 실행할 때 뭔가를 내려받는 것"**들이다. DataGrip 드라이버, VSCode 확장의 언어 서버, terminal 플러그인의 Python 의존성. 인터넷 PC에서 **한 번 실행까지 해본 상태**로 가져가는 게 안전하다.
- Docker 이미지는 버전 태그와 Dockerfile을 함께 남겨야 나중에 재현할 수 있다.
- 남은 숙제: excalidraw 자동 정렬 스크립트, terminal 플러그인 python3 spawn 에러 원인 확정.

## 관련 글

- [[002_airgapped_deploy_checklist|배포 준비물 체크리스트]] — 서비스 배포 관점의 체크리스트
