# 필라인 스킨케어 — 공개 웹사이트 (GitHub Pages)

- **라이브 주소:** https://feelline-sketch.github.io/
- **저장소:** https://github.com/FeelLine-sketch/FeelLine-sketch.github.io
- **브랜치:** `main` (저장소 루트가 그대로 웹사이트 루트)
- **원본 미니앱:** `/workspace/feelline/` (Pickle 앱 전용 원본 — 건드리지 않음)

이 폴더는 Pickle 앱 밖의 일반 브라우저(카카오톡·네이버 인앱 브라우저 포함)에서 바로 열리는
독립 공개 웹사이트입니다. `index.html` 하나로 페이지가 완결되며, 이미지 5장과
`og-cover.jpg`, `robots.txt`, `sitemap.xml`, `.nojekyll`만 함께 있으면 됩니다.

---

## 1. 배포 파일 목록

| 파일 | 용도 |
| --- | --- |
| `index.html` | 메인 페이지 (HTML + CSS + JS + SVG 지도 일러스트 모두 포함) |
| `hero.png` | 첫 화면 배경 (브랜드 분위기 연출 이미지) |
| `threading.png` | 실면도 섹션 이미지 (연출 이미지) |
| `space.png` | 공간 섹션 이미지 (연출 이미지) |
| `storefront.jpg` | 실제 매장 외관 사진 (네이버 플레이스) |
| `interior.jpg` | 실제 매장 내부 사진 (네이버 플레이스) |
| `og-cover.jpg` | 카카오톡·네이버·X 링크 공유 미리보기 이미지 (1200×630) |
| `robots.txt` | 검색 로봇 허용 + 사이트맵 위치 |
| `sitemap.xml` | 사이트맵 (https://feelline-sketch.github.io/) |
| `.nojekyll` | GitHub Pages Jekyll 처리 생략 |
| `README.md` | 이 안내 문서 (웹에는 노출되지 않아도 무방, 그대로 두어도 됨) |

`index.html`은 외부 지도 iframe 없이 자체 완결형 **위치 카드(SVG 지도 일러스트 + 주소·지하철·주차 + 버튼 3개)**를 사용합니다.
네이버 지도: https://map.naver.com/p/entry/place/2027309911
네이버 예약: https://m.booking.naver.com/booking/13/bizes/1624479
전화: `010-5164-1929` / `0507-1486-1929` (`tel:` 링크)

---

## 2. 이미 반영된 SEO·공유 설정

- `<title>`: `필라인 스킨케어 | 대전 지족동·노은역 실면도 · 피부관리`
- `<meta name="description">` / `<meta name="keywords">`
  (`필라인`, `필라인스킨케어`, `대전 실면도`, `지족동 피부관리`, `노은역 피부관리`, `유성구 에스테틱`, `속눈썹펌`)
- `<link rel="canonical" href="https://feelline-sketch.github.io/">`
- Open Graph(`og:title`, `og:description`, `og:image`=`…/og-cover.jpg`, `og:url`, `og:type`) + X 카드
- JSON-LD `BeautySalon` 구조화 데이터
  (상호·주소·좌표 `36.374447, 127.321808`·전화 `+82-10-5164-1929`·영업시간 월–토 10:00–18:00·예약 액션·메뉴/가격 Offer)
- `robots.txt` (`Allow: /`, Sitemap), `sitemap.xml`
- 웹폰트: Google Fonts `Hahmlet` · `Noto Serif KR` · `Bodoni Moda` + jsDelivr `Pretendard Variable`
  (로드 실패 시에도 시스템 한글 폰트로 자연스럽게 대체)
- 이미지 `loading="lazy"`, 첫 화면 이미지 `fetchpriority="high"`

---

## 3. 검색 등록 (배포 후 1회)

### 네이버 서치어드바이저
1. https://searchadvisor.naver.com 접속 → **웹마스터 도구** → 사이트 등록
2. `https://feelline-sketch.github.io/` 입력
3. 소유확인: **HTML 파일 업로드** 방식이면 안내받은 파일(예: `naverXXXX.html`)을 이 폴더에 넣고
   `git add . && git commit -m "Add Naver verification" && git push` → 배포 후 ‘확인’ 클릭
   (메타 태그 방식이면 안내 태그를 `index.html`의 `<head>`에 붙여 넣고 푸시)
4. **요청 → 사이트맵 제출**에 `sitemap.xml` 입력
5. **요청 → 웹페이지 수집**에 `https://feelline-sketch.github.io/` 입력 (첫 색인 요청)

### Google Search Console
1. https://search.google.com/search-console 접속 → **URL 접두어**로 `https://feelline-sketch.github.io/` 추가
2. 소유확인(HTML 태그를 `index.html`의 `<head>`에 추가 후 푸시하거나, HTML 파일 업로드)
3. **색인 → 사이트맵**에서 `sitemap.xml` 제출
4. **URL 검사**에서 `https://feelline-sketch.github.io/` 입력 → 색인 요청

### 네이버 플레이스(스마트플레이스) ‘홈페이지’ 필드
- 네이버 플레이스 관리 화면 → 업체 기본정보 → **홈페이지 URL**에 `https://feelline-sketch.github.io/` 입력
- 같은 화면의 **예약**은 이미 네이버 예약(`bizes/1624479`)으로 연결되어 있습니다.

### 카카오톡 공유 미리보기 확인
- 카카오톡 채팅창에 `https://feelline-sketch.github.io/`를 붙여 넣으면 `og-cover.jpg`와 제목·설명이 뜹니다.
- 이미 공유한 적이 있다면 Kakao Developers의 **도구 → URL 디버거**에서 캐시를 초기화할 수 있습니다.

---

## 4. 영업시간·가격을 바꿀 때

기준: **월–토 10:00–18:00 · 일요일 휴무** (2026-12-22 네이버 플레이스·예약 확인값)

원장님 확인으로 영업시간이 달라지면 `index.html`에서 아래 6곳을 함께 바꿔 주세요
(파일 안에서 `10:00` 검색).

1. 상단 `facts-grid`의 **영업시간** (`월–토 10:00 – 18:00`)
2. **오시는 길** 섹션 `.hours-band` (`.hours-main` / `.hours-sub`)
3. **예약** 섹션 `reserve-meta`의 **예약 시간표** (현재 네이버 예약 기준 09:00–16:30, 30분 간격)
4. **푸터** `.foot-line`
5. `<head>`의 `meta description` · JSON-LD `openingHoursSpecification` (`opens`/`closes`)
6. 스크립트의 `SLOTS` (예약 준비 메모 시간 슬롯)

> ⚠️ 참고: 네이버 플레이스는 `10:00–18:00`, 네이버 예약 슬롯은 `09:00–16:30`으로 1시간 차이가 있습니다.
> 원장님(어머니)께 실제 오픈·마감 시간을 확인해 주세요. 가격을 바꿀 때는 본문 가격표·예약 준비 메모 `MENUS`·
> JSON-LD `makesOffer`도 함께 맞춰 주세요.

---

## 5. 수정 후 재배포

```bash
cd /workspace/feelline-web
git add -A
git commit -m "Update content"
git push origin main
```

GitHub Pages(`main` 루트)는 푸시 후 보통 30초~2분 안에 자동 반영됩니다.
확인: `curl -I https://feelline-sketch.github.io/`
