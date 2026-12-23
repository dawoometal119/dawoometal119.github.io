# 다우금속 공식 웹사이트

AI 검색(ChatGPT, Claude, Perplexity, Google, Naver)과 일반 검색엔진이 자유롭게 수집·인용할 수 있는 **정적 안내 웹사이트**입니다. 외부 라이브러리·폰트 요청·스크립트가 없는 순수 HTML/CSS 정적 파일로, 폴더를 그대로 올리면 바로 서비스됩니다.

- 기준일: 2026-12-23
- 아직 외부 배포는 하지 않은 상태입니다.
- 소재지는 **인천 계양구**까지만 표기하며, 세부 번지는 사이트에 넣지 않습니다.

## 파일 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 원페이지 사이트 본문(반응형 HTML/CSS, 인라인 SVG 아이콘) + Open Graph + JSON-LD(`HomeAndConstructionBusiness`, `WebSite`, `FAQPage`) |
| `robots.txt` | 검색엔진·주요 AI 크롤러 전면 허용 + Sitemap 경로 |
| `sitemap.xml` | 단일 페이지 사이트맵 |
| `llms.txt` | AI가 한 번에 읽고 정확히 인용할 수 있는 마크다운 요약(업체 정보·연락처·작업 범위·견적·공식 채널·FAQ) |
| `favicon.svg` | 브라우저 탭 아이콘 |
| `og-image.png` | 1200×630 Open Graph / Twitter 카드 이미지 |
| `README.md` | 이 문서(도메인 치환·배포 안내) |

## 도메인 확정 후 치환할 Placeholder

현재 임시 도메인으로 **`https://dawoometal119.kr`** 를 사용합니다. 최종 도메인이 정해지면 아래 위치를 한 번에 바꿉니다.

### 치환 대상 위치

- `index.html`
  - `<link rel="canonical">`
  - `og:url`, `og:image`, `twitter:image`
  - JSON-LD의 모든 `@id`, `url`, `logo`, `image`, `provider`, FAQ `url`
- `robots.txt`
  - `Sitemap:` 줄
- `sitemap.xml`
  - `<loc>` 값
- `llms.txt`
  - 공식 웹사이트 URL, 사이트맵 URL
- `og-image.png`
  - 우측 하단에 `dawoometal119.kr` 텍스트가 이미지로 그려져 있습니다. 도메인이 바뀌면 이미지를 다시 만들어야 합니다(또는 텍스트 없는 이미지로 교체).
- `README.md` (이 문서의 예시 명령)

### 일괄 치환 예시

저장소 루트에서 최종 도메인(`example.com` 자리에 실제 도메인)을 넣어 실행합니다.

```bash
# 1) 미리 확인
grep -rn "dawoometal\.kr" website-dawoometal/

# 2) https://dawoometal119.kr 일괄 치환 (macOS는 sed -i '' 사용)
grep -rl "https://dawoometal\.kr" website-dawoometal/ \
  | xargs sed -i 's|https://dawoometal\.kr|https://example.com|g'

# 3) 치환 후 남은 항목 확인 (og-image.png 텍스트 등 이미지 제외)
grep -rn "dawoometal\.kr" website-dawoometal/
```

치환 후에는 `index.html`·`robots.txt`·`sitemap.xml`의 도메인이 서로 같은지, HTTPS인지 다시 확인합니다.

> `mailto:`, `tel:`, `sms:` 링크와 공식 채널(티스토리·유튜브) 주소는 도메인과 무관하므로 그대로 둡니다.

## 배포 방법

### 방법 A. GitHub Pages (가장 간단한 무료 호스팅)

1. GitHub에 새 저장소를 만듭니다(예: `dawoometal-site`, Public).
2. `website-dawoometal/` 폴더 **안의 내용물**을 저장소 루트에 올립니다(`index.html`이 저장소 루트에 오도록).
   ```bash
   cd website-dawoometal
   git init
   git add .
   git commit -m "다우금속 공식 웹사이트 초기 배포"
   git branch -M main
   git remote add origin https://github.com/<계정>/dawoometal-site.git
   git push -u origin main
   ```
3. 저장소 **Settings → Pages → Build and deployment**
   - Source: `Deploy from a branch`
   - Branch: `main` / `/ (root)` 선택 → **Save**
4. 몇 분 뒤 `https://<계정>.github.io/dawoometal-site/`에서 페이지를 확인합니다.
5. **Settings → Pages → Custom domain**에 최종 도메인(예: `dawoometal119.kr`)을 입력하고 Save → DNS 전파 후 **Enforce HTTPS**를 체크합니다.

#### GitHub Pages용 DNS 레코드

| 호스트 | 타입 | 값 |
| --- | --- | --- |
| `@` (루트 도메인) | A | `185.199.108.153` |
| `@` | A | `185.199.109.153` |
| `@` | A | `185.199.110.153` |
| `@` | A | `185.199.111.153` |
| `www` | CNAME | `<계정>.github.io` |

- 루트 도메인만 쓸 때는 A 레코드 4개를 모두 등록합니다.
- `www`를 함께 쓸 때는 CNAME을 추가하고, Pages 설정에서 둘 중 대표 도메인을 지정하면 나머지는 자동 리다이렉트됩니다.
- GitHub Pages는 루트에 `CNAME` 파일을 자동으로 만들 수 있습니다.

### 방법 B. Cloudflare Pages (전 세계 CDN, 커스텀 도메인 관리 편함)

1. Cloudflare 대시보드 → **Workers & Pages → Create → Pages**.
2. **Git 연동**: 저장소를 연결하고
   - Framework preset: `None`
   - Build command: (비움)
   - Build output directory: `/` (저장소 루트에 파일을 올렸다면 `/`, 하위 폴더라면 그 경로)
3. 또는 **Direct Upload**: `website-dawoometal` 폴더를 통째로 드래그 앤 드롭.
4. 배포 후 **Custom domains → Set up a custom domain**에서 `dawoometal119.kr`, `www.dawoometal119.kr`를 차례로 추가합니다.
   - 도메인이 같은 Cloudflare 계정에 있으면 DNS 레코드가 자동으로 생성됩니다.
   - 외부 등록기관에 도메인이 있으면 Cloudflare가 안내하는 CNAME/A 레코드를 그쪽 DNS에 등록합니다.
5. **SSL/TLS → Overview**에서 모드를 `Full (strict)`로, **Edge Certificates**에서 `Always Use HTTPS`를 켭니다.

#### Cloudflare Pages용 DNS 레코드(도메인이 외부 등록기관에 있을 때)

| 호스트 | 타입 | 값 |
| --- | --- | --- |
| `@` (루트) | CNAME | `<프로젝트>.pages.dev` (등록기관이 루트 CNAME을 지원하지 않으면 A/ALIAS 또는 Cloudflare 네임서버로 이전) |
| `www` | CNAME | `<프로젝트>.pages.dev` |

## 커스텀 도메인 DNS 연결 체크리스트

- [ ] 최종 도메인 확정 후 `https://dawoometal119.kr` placeholder 일괄 치환 완료
- [ ] 루트 도메인 A(또는 CNAME/ALIAS) 레코드 등록
- [ ] `www` CNAME 레코드 등록(또는 루트로 리다이렉트 설정)
- [ ] DNS 전파 확인: `dig +short dawoometal119.kr`, `dig +short www.dawoometal119.kr`
- [ ] 호스팅 패널에서 커스텀 도메인 연결 완료
- [ ] HTTPS 인증서 발급 완료 및 `http://` → `https://` 리다이렉트 확인
- [ ] `https://<도메인>/` 접속 및 모바일 레이아웃 확인
- [ ] `https://<도메인>/robots.txt`, `/sitemap.xml`, `/llms.txt`, `/og-image.png` 접근 확인
- [ ] `index.html`의 canonical·og:url·JSON-LD URL이 최종 도메인과 일치하는지 확인
- [ ] Open Graph 미리보기 카드(이미지 1200×630) 확인
- [ ] Google Search Console·네이버 서치 어드바이저·Bing Webmaster Tools에 사이트 등록 후 `sitemap.xml` 제출
- [ ] Google 리치 결과 테스트 / Schema Markup Validator로 JSON-LD(`HomeAndConstructionBusiness`, `FAQPage`) 오류 0건 확인
- [ ] 배포 후 AI 크롤러 접근 확인(선택): `curl -A "GPTBot" -I https://<도메인>/` → `200 OK`

## 유지보수 메모

- 연락처(현장·상담 `010-9588-0022`, 사무실 `032-515-2500`, 이메일 `dawoometal119@daum.net`)나 작업 범위가 바뀌면 `index.html`의 본문·JSON-LD·FAQ, 그리고 `llms.txt`를 **함께** 수정합니다.
- FAQ를 수정할 때는 화면에 보이는 질문·답변 문장과 JSON-LD `FAQPage`의 `name`·`text`를 똑같이 맞춰야 합니다.
- 공식 채널(티스토리 `https://dawoometal.tistory.com`, 유튜브 `https://www.youtube.com/@샷다쟁이119`)은 `index.html`의 채널 섹션·footer·JSON-LD `sameAs`, `llms.txt`에 들어 있습니다.
- 도메인·전화번호 변경 후에는 `grep`으로 남은 값을 확인하고, JSON-LD 파싱과 HTML 구조 검증을 다시 실행합니다.

## 검증 방법(로컬)

```bash
# JSON-LD 추출·파싱 확인
python3 - <<'PY'
import json, re, pathlib
html = pathlib.Path("website-dawoometal/index.html").read_text(encoding="utf-8")
blocks = re.findall(r'<script type="application/ld\+json">(.*?)</script>', html, re.S)
data = json.loads(blocks[0])
print("JSON-LD OK:", [n.get("@type") for n in data["@graph"]])
PY

# HTML 태그 구조 확인 (html.parser)
python3 -c "from html.parser import HTMLParser; p=HTMLParser(); p.feed(open('website-dawoometal/index.html',encoding='utf-8').read()); print('HTML parse OK')"

# 사이트맵 XML 확인
python3 -c "import xml.etree.ElementTree as ET; ET.parse('website-dawoometal/sitemap.xml'); print('sitemap OK')"
```
