# URC 홈페이지 인수인계 문서

이 문서는 연세대학교 도시공학과 대체투자학회 URC 홈페이지의 다음 운영자와 AI 작업자를 위한 기준 문서입니다. 내용 변경, 사진 교체, 배포, 도메인 문제를 이 문서 순서대로 처리하면 됩니다.

최종 갱신: 2026-09-20

## 1. 서비스 현황

| 항목 | 현재 값 / 담당 서비스 |
| --- | --- |
| 운영 도메인 | `https://urcyonsei.com/` |
| 보조 도메인 | `https://www.urcyonsei.com/` |
| Vercel 기본 주소 | `https://urc-site-henna.vercel.app/` |
| GitHub 저장소 | `https://github.com/kimjoon5/urc-site` |
| 기본 브랜치 | `main` |
| 배포 방식 | `main` 브랜치에 push하면 Vercel이 자동 빌드·배포 |
| 도메인 등록기관 | Café24 — 갱신·소유자 정보·네임서버 관리만 담당 |
| DNS 관리 | Cloudflare |

**중요:** 이 사이트는 워드프레스가 아니라 정적 HTML 사이트입니다. 워드프레스는 이전 사이트이며, 현재 사이트 수정은 GitHub 저장소에서만 합니다.

## 2. 작업 폴더와 구조

로컬 작업 폴더는 아래 위치입니다.

```text
C:\Users\김준오\Pictures\Screenshots\URC FOR 저장\자소서\urc-site
```

```text
urc-site/
├─ data/                 # 사람이 수정할 내용(JSON)
├─ assets/
│  ├─ css/style.css      # 전체 디자인·반응형 레이아웃
│  ├─ js/main.js         # 탭·기수 선택·스크롤·애니메이션
│  ├─ img/               # 모든 이미지·사진·로고
│  └─ fonts/             # 홈 히어로용 Cormorant Garamond 글꼴
├─ tools/build.py        # JSON → 실제 HTML 생성기
├─ index.html            # 생성 결과물: Home
├─ about-us/index.html   # 생성 결과물
├─ curriculum/index.html # 생성 결과물
├─ research/index.html   # 생성 결과물: 화면 표기는 Project
├─ network/index.html    # 생성 결과물
├─ join-us/index.html    # 생성 결과물
└─ URC_SITE_HANDOVER.md  # 이 문서
```

`index.html` 및 각 하위 폴더의 `index.html`은 **생성 파일**입니다. 직접 수정하지 말고 `data/`, `assets/`, `tools/build.py`를 수정한 뒤 빌드합니다. 직접 바꾼 HTML은 다음 빌드에서 사라집니다.

## 3. 페이지별 내용 수정 위치

| 수정 대상 | 수정 파일 | 주로 쓰는 항목 |
| --- | --- | --- |
| 상단 메뉴·푸터·연락처 | `data/site.json` | `nav`, `footer.contacts` |
| Home 문구·메인 사진 | `data/home.json` | `hero.title`, `hero.tagline`, `hero.photo` |
| About Us 소개·연혁·인사말 | `data/about.json` | `intro`, `history`, `greetings` |
| Curriculum 세션·외부 활동 | `data/curriculum.json` | `sessions`, `external`, `networking` |
| Project의 Market / Issue / IM | `data/research.json` | `groups` |
| Advisors·기수별 멤버·이력 | `data/network.json` | `members`, `advisors` |
| Join Us 모집 일정·FAQ | `data/join.json` | `recruit`, `faq` |
| 디자인·간격·글자·모바일 | `assets/css/style.css` | CSS 클래스 |
| 탭 동작·기수 선택·스크롤 | `assets/js/main.js` | JavaScript |

### Project 수정 규칙

`data/research.json`의 `groups` 순서는 다음과 같습니다.

1. `Market Report`: `images`에 `{ "path": "assets/img/파일명", "alt": "설명" }` 형태로 사진을 추가합니다.
2. `Issue Report`: `semesters`에 `{ "id": "26-2", "label": "26-2", "topics": ["항목 1", "항목 2"] }` 형태로 학기를 추가합니다. 표지 사진이 있으면 `image`, `image_alt`를 추가합니다.
3. `IM Project`: `semesters`에 `categories`를 넣습니다. 예시는 아래와 같습니다.

```json
{
  "id": "26-2",
  "label": "26-2",
  "image": "assets/img/project-im-26-2.jpg",
  "image_alt": "표지 설명",
  "categories": [
    { "title": "실물", "items": ["프로젝트 A"] },
    { "title": "개발", "items": ["프로젝트 B"] }
  ]
}
```

- 가장 최근 학기를 먼저 보이게 하려면 `semesters` 배열의 맨 앞에 넣습니다.
- `id`는 해당 리포트 안에서 중복되면 안 됩니다.
- IM Project의 실물·개발은 카드형 박스가 아니라 같은 줄에서 시작하는 구분선 목록 디자인입니다.

### 멤버 추가·수정 규칙

1. 사진을 `assets/img/`에 넣습니다. 이름은 `member-6th-07.jpg`처럼 기수와 번호가 드러나게 짓습니다.
2. `data/network.json`의 해당 기수 `members` 배열에 아래 형태로 추가합니다.

```json
{
  "name": "이름",
  "role": "회장",
  "dept": "도시공학과 00",
  "careers": ["회사 또는 이력 1", "회사 또는 이력 2"],
  "photo": "assets/img/member-6th-07.jpg"
}
```

- 역할이 없으면 `"role": null`을 사용합니다.
- Founder 중 김재헌·김재준·윤현수·최윤혁은 현재 `Co-founder` 역할 표기가 있습니다. 신정범·송재홍은 각각 회장·부회장 표기를 유지합니다.
- 길이가 긴 이력은 카드 안에서 자동 줄바꿈됩니다.

### 사진 교체 규칙

1. 새 사진을 `assets/img/`에 저장합니다.
2. 데이터 JSON 또는 `tools/build.py`의 사진 경로를 새 파일명으로 변경합니다.
3. 반드시 빌드 후 생성 HTML에 새 파일 경로가 반영됐는지 확인합니다.

현재 주요 히어로 사진 경로:

| 페이지 | 실제 사용 파일 |
| --- | --- |
| Home | `assets/img/home-hero.jpg` (`data/home.json`) |
| About Us | `assets/img/hero-about.jpg` |
| Curriculum | `assets/img/hero-curriculum.jpg` |
| Project | `assets/img/hero-research.jpg` |
| Network | `assets/img/hero-network.jpg` |
| Join Us | `assets/img/hero-join.png` |

`assets/img/hero-join.jpg`, `assets/img/member-4th-06.jpg`는 과거 파일입니다. 현재 Join Us는 `hero-join.png`, 황현종은 `member-4th-06.png`를 사용합니다. 과거 파일은 확인 전 삭제하지 않습니다.

## 4. 필수 작업 절차

PowerShell에서 프로젝트 폴더로 이동합니다.

```powershell
cd "C:\Users\김준오\Pictures\Screenshots\URC FOR 저장\자소서\urc-site"
```

### A. 내용 또는 이미지 수정 후

```powershell
# 1) JSON/CSS/JS를 수정한 뒤 HTML 다시 생성
python tools\build.py

# 2) 공백·문법 관련 변경 사항 확인
git diff --check
git status --short

# 3) 변경 내용 확인
git diff

# 4) 변경한 파일만 저장소 반영 및 배포 시작
git add <변경한_파일_또는_폴더>
git commit -m "간단한 변경 설명"
git push origin main
```

Vercel은 `main` push 뒤 자동 배포합니다. 보통 1~2분 뒤 반영됩니다. 배포 상태는 Vercel 프로젝트의 **Deployments** 또는 **Settings → Domains**에서 확인합니다.

### B. 로컬에서 미리 보기

```powershell
python -m http.server 8000
```

브라우저에서 `http://localhost:8000`을 엽니다. 종료는 터미널에서 `Ctrl + C`입니다.

### C. 변경하지 말아야 할 것

- `data/*.json`을 수정한 뒤 빌드 없이 push하지 않습니다.
- 생성된 HTML만 수정하지 않습니다.
- 작업 범위와 관계없는 사진·CSS·데이터를 삭제하지 않습니다.
- `git reset --hard`, 강제 push는 사용하지 않습니다.
- 연락처·로그인·API 키·도메인 계정 비밀번호는 코드나 문서에 기록하지 않습니다.

## 5. 디자인·동작의 현재 기준

- 전역 스타일: `assets/css/style.css`
- 기본 한글 폰트: Pretendard (외부 CDN)
- Home 영문 히어로: 사이트 내부 `assets/fonts/`의 Cormorant Garamond를 preload합니다. Google Fonts 링크를 다시 추가하면 첫 화면에서 글꼴이 잠깐 바뀌는 현상(FOUT)이 재발할 수 있습니다.
- 페이지는 섹션형 레이아웃이지만 휠·터치 스크롤은 자연스럽게 움직입니다. 강제 스크롤 스냅이나 휠 가로채기를 다시 추가하지 않습니다.
- Project의 학기 탭과 Network의 기수 탭은 `assets/js/main.js`가 처리합니다. JSON에서 `id`, `slug`가 중복되지 않도록 합니다.
- 데스크톱에서 Issue Report와 IM Project의 긴 항목은 넓은 본문 폭을 쓰고 줄바꿈을 최소화합니다. 모바일에서는 화면 폭에 맞게 줄바꿈됩니다.

## 6. 도메인·DNS 인수인계

### 역할 분리

| 서비스 | 해야 하는 일 | 하지 않는 일 |
| --- | --- | --- |
| Café24 | 도메인 갱신, 소유자 정보, 네임서버 변경 | 현재 DNS 레코드 수정 |
| Cloudflare | DNS 레코드, SSL/TLS 관련 설정 | 사이트 코드 배포 |
| Vercel | `main` 배포, 도메인 연결, HTTPS 인증서 | 도메인 소유권·갱신 |
| GitHub | 소스 코드와 변경 이력 보관 | DNS 설정 |

현재 Cloudflare 권한 네임서버는 아래 두 개입니다.

```text
lara.ns.cloudflare.com
zod.ns.cloudflare.com
```

현재 Vercel 연결 레코드:

| Cloudflare 레코드 | 값 | Proxy |
| --- | --- | --- |
| `A` / `@` | `216.198.79.1` | DNS only (회색 구름) |
| `CNAME` / `www` | `6ca42a15a9cb60b2.vercel-dns-017.com` | DNS only (회색 구름) |

**메일 관련 MX·TXT 레코드는 삭제하거나 바꾸지 않습니다.** Cloudflare에 옮길 때 기존 Café24에서 스캔된 MX, SPF TXT, Google site-verification TXT를 유지했습니다.

### 도메인이 이전 워드프레스 화면을 보일 때

네임서버를 Café24에서 Cloudflare로 처음 바꾼 직후에는 통신사 DNS 캐시 때문에 일부 사람에게 이전 워드프레스 화면이 최대 24~48시간 보일 수 있습니다. 이는 코드가 되돌아간 것이 아닙니다.

확인 순서:

1. Vercel Domains에서 `urcyonsei.com`, `www.urcyonsei.com`이 모두 `Valid Configuration`인지 봅니다.
2. Cloudflare Overview에서 도메인이 `Active`인지 봅니다.
3. Cloudflare DNS의 `@`, `www` 레코드가 위 값과 일치하는지 봅니다.
4. 문제가 전파 직후라면 기다립니다. 급한 공유는 Vercel 기본 주소를 사용합니다.

```text
https://urc-site-henna.vercel.app/
```

## 7. AI 작업자용 요청 템플릿

새 AI에게 아래 내용을 함께 전달하면 안전하게 이어갈 수 있습니다.

```text
URC 사이트 저장소를 수정해 주세요.
먼저 URC_SITE_HANDOVER.md를 읽고, 변경 대상은 data/ 또는 assets/에서 찾으세요.
생성 HTML을 직접 편집하지 말고 python tools\build.py를 실행하세요.
git diff --check로 확인한 뒤, 변경사항만 commit하고 main에 push하세요.
도메인·DNS·Cloudflare·Café24 설정은 요청받지 않은 이상 바꾸지 마세요.
```

## 8. 문제 해결 빠른 표

| 증상 | 먼저 확인할 것 |
| --- | --- |
| 수정 내용이 사이트에 없음 | `git push origin main` 성공 여부, Vercel 최신 Deployment 상태, 강력 새로고침 |
| 페이지 내용이 갑자기 사라짐 | JSON 문법 오류 또는 빌드 누락 여부 |
| 탭을 눌러도 항목이 안 바뀜 | `id` 중복 여부, `assets/js/main.js` 로드 여부 |
| 사진이 안 보임 | `assets/img/` 실제 파일명과 JSON/빌드 경로 일치 여부, 대소문자 확인 |
| 글꼴이 처음에 바뀜 | Cormorant local preload 및 `assets/fonts/` 파일 유지 여부 |
| 사이트가 예전 워드프레스로 보임 | DNS 전파 여부와 Cloudflare/Vercel 상태 확인 |

## 9. 백업

로컬 상위 폴더에 2026-09-17 기준 백업이 있습니다.

```text
urc-site-files-backup-20260917.zip      # 사이트 파일 백업
urc-site-main-backup-20260917.bundle    # Git 이력 복원용 백업
```

새 학기 또는 대규모 수정 전에는 같은 방식으로 ZIP과 Git bundle 백업을 새로 만들어 두는 것을 권장합니다.
