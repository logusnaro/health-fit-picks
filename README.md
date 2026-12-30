# 건강, 식단, 운동 비교 노트 (`health-fit-picks`)

공식 스펙과 판매가를 대조해 정리하는 건강, 식단, 운동 비교 사이트입니다.
GitHub Pages로 배포되며, 정적 HTML/CSS만 사용합니다(빌드 과정 없음).
기존 `baby-home-picks`(살림, 육아 가전 비교 노트)의 66~70호 5편을 분리해 1~5호로 옮겨 만든 2호기입니다.

- 라이브 사이트: https://logusnaro.github.io/health-fit-picks/
- 1호 글(닭가슴살 4종 비교): https://logusnaro.github.io/health-fit-picks/posts/chicken-breast-2026.html (짧은 주소 `/1`)
- 2호 글(프로틴, 단백질 음료 4종 비교): https://logusnaro.github.io/health-fit-picks/posts/protein-drink-2026.html (짧은 주소 `/2`)
- 3호 글(마사지건 4종 비교): https://logusnaro.github.io/health-fit-picks/posts/massage-gun-2026.html (짧은 주소 `/3`)
- 4호 글(rTG 오메가3 4종 비교 (부부, 임산부 겸용)): https://logusnaro.github.io/health-fit-picks/posts/rtg-omega3-2026.html (짧은 주소 `/4`)
- 5호 글(마그네슘 4종 비교): https://logusnaro.github.io/health-fit-picks/posts/magnesium-2026.html (짧은 주소 `/5`)

## 카테고리 (홈 필터)

- `전체 5`
- `식단, 음료 2`: 1호 닭가슴살, 2호 프로틴, 단백질 음료
- `영양제 2`: 4호 rTG 오메가3, 5호 마그네슘
- `회복, 홈트 1`: 3호 마사지건

## 폴더 구조

```
index.html                        홈, 최신 비교 노트 카드(5호~1호) + 실시간 검색 + 카테고리 필터 + 원칙
posts/chicken-breast-2026.html         1호, 닭가슴살 4종 비교 (가격 조회 2026-12-30)
posts/protein-drink-2026.html          2호, 프로틴, 단백질 음료 4종 비교 (가격 조회 2026-12-30)
posts/massage-gun-2026.html            3호, 마사지건 4종 비교 (가격 조회 2026-12-30)
posts/rtg-omega3-2026.html             4호, rTG 오메가3 4종 비교 (부부, 임산부 겸용) (가격 조회 2026-12-30)
posts/magnesium-2026.html              5호, 마그네슘 4종 비교 (가격 조회 2026-12-30)
1.html ~ 5.html                  짧은 주소 리다이렉트(/health-fit-picks/1 등, meta refresh + JS, noindex)
1/ ~ 5/                          짧은 주소 슬래시 경로용 index.html (같은 내용)
assets/style.css                 공통 스타일 (모바일 우선, 에메랄드/틸 포인트 컬러, v=1)
assets/favicon.svg               파비콘 (에메랄드 심박 아이콘)
assets/og-cover.png              OpenGraph 공유 이미지 (1200x630)
assets/img/cover-*.jpg           홈 카드 대표 콜라주 5장 (1200x675)
assets/img/1-*.jpg ~ 5-*.jpg     1~5호 실물 제품 사진 20장 (글당 4장, 공식몰, 제조사 공개 이미지)
feed.xml                         RSS 2.0 피드 (5편 전체)
robots.txt, sitemap.xml          검색엔진용 (sitemap 6개 URL: 홈 + 5편)
.nojekyll                        Jekyll 처리 건너뛰기
```

## SEO 구조

- **홈 실시간 검색**: 카테고리 필터 위 검색창(`#search-input`)이 5개 카드의 `data-search`(제목, 요약, 카테고리, 모델, 해시태그)를 즉시 필터링합니다. 결과 개수는 `#cat-status`, 초기화 버튼은 `#search-clear`.
- **구조화 데이터**: 홈은 `WebSite` + `ItemList`(5개), 각 글은 `BreadcrumbList` + `Article` + `FAQPage`(본문 "이건 꼭 확인하세요" 체크 카드에서 추출한 3문항)를 JSON-LD `@graph`로 넣습니다.
- **내부 링크**: 각 글 하단 `함께 비교하면 좋은 글` 섹션에 나머지 4편으로 가는 카드 링크가 있습니다.
- **title, meta description**: 구매 의도 키워드(`2026`, `비교`, `가격`, `추천`)를 모든 글에 포함합니다.
- **크롤링**: `sitemap.xml` 6 URL(lastmod 2026-12-30), `feed.xml` RSS 2.0 5편, `robots.txt` `Allow: /` + `Sitemap:`.
- **패밀리 링크**: 홈, 글 하단에 1줄로 `살림, 육아 가전 비교 노트`(https://logusnaro.github.io/baby-home-picks/)와 `2027 부모 지원금 계산기`(https://logusnaro.github.io/parent-benefit-2027/)를 연결합니다.
- 새로 쓰는 UI, 카피, 메타 문구에는 중간 점(U+00B7)을 쓰지 않고 쉼표(,), 슬래시(/), 밑줄(_)을 씁니다.

## 새 글 추가 방법

1. `posts/magnesium-2026.html`을 복사해 `posts/<슬러그>.html`로 저장하고 내용을 바꿉니다.
   - `<title>`, `<meta name="description">`, `<link rel="canonical">`, Open Graph(`og:url`, `og:title`, `og:description`), JSON-LD의 URL과 제목을 새 주소로 바꿉니다.
   - 상단, 하단 대가성 문구(`쿠팡 파트너스 활동의 일환으로...`)와 하단 고정 바를 유지합니다.
   - 모델별 테마 색은 `<section class="model" style="--mc:#...;--mc-soft:#...;--mc-tint:#...">` 인라인 값으로 지정합니다.
2. 짧은 주소가 필요하면 `1.html`/`1/index.html`을 복사해 `N.html`/`N/index.html`로 만들고 URL과 제목을 바꿉니다(HTTP 200 + `noindex, follow` 리다이렉트).
3. `index.html`의 "최신 비교 노트" 영역 맨 위에 새 글 카드를 추가하고, 대표 콜라주를 `assets/img/cover-*.jpg`로 만듭니다. 카드 수에 맞춰 필터 버튼 숫자(`전체 N`, 카테고리별 N)와 ItemList JSON-LD도 함께 갱신합니다.
4. `sitemap.xml`에 새 글 URL을 추가하고 `lastmod`를 갱신하며, `feed.xml`에 새 item을 맨 위에 추가합니다.
5. `git add . && git commit -m "post: ..."` 후 `main`과 `gh-pages` 두 브랜치에 모두 푸시합니다. 1~2분 뒤 Pages에 자동 반영됩니다.

## 쿠팡 파트너스 링크 연결 방법 (1~5호)

- 1~5호 20개 모델의 구매 버튼은 아직 링크가 없어 **`<button class="btn-buy is-pending" data-coupas="pending" data-model="...">`** 로 "쿠팡 최저가 보기 (링크 준비 중)" 비활성 상태입니다.
- 실제 단축 링크(`https://link.coupang.com/a/...`)를 받으면 해당 `<button>`을 아래처럼 `<a>`로 바꾸면 바로 켜집니다.

```html
<a class="btn-buy" href="https://link.coupang.com/a/XXXX"
   target="_blank" rel="sponsored noopener noreferrer" data-coupas="linked" data-model="...">
  <span><span class="btn-label">모델명 쿠팡 최저가 보기</span>
  <small>쿠팡 파트너스 활동 링크, 새 창으로 열립니다</small></span>
  <span class="arrow" aria-hidden="true">→</span>
</a>
```

## 이미지 규칙과 출처

- 제품 사진은 브랜드 공식몰, 공식 홈페이지의 공개 제품 이미지를 사용하고, 각 `<figcaption>`에 출처를 적습니다.
- 1호(닭가슴살): 랭킹닭컴(맛있닭 공식몰), 허닭 공식몰, 바르닭 공식몰, 한끼통살 공식몰.
- 2호(프로틴 음료): 마이프로틴 코리아 공식몰, 칼로바이 공식몰, 빙그레 공식 홈페이지, 매일유업 공식몰.
- 3호(마사지건): 테라바디 공식몰, Hyperice 대한민국 공식 홈페이지, 제스파 공식몰, Xiaomi 대한민국.
- 4호(rTG 오메가3): 종근당건강몰, 안국건강 공식몰, GNC 코리아, 나우푸드 공식몰.
- 5호(마그네슘): 종근당건강몰, 안국건강 공식몰, 나우푸드 공식몰, 현대웰니스(솔가 공식 수입사).
- 실물 사진 20장은 `assets/img/1-*.jpg` ~ `5-*.jpg` (PNG 4장 포함)이고, 홈 카드 커버 `cover-*.jpg` 5장은 위 실물 사진 4장을 1200x675로 합성한 콜라주입니다.
- 공개 판매 페이지의 제품 사진은 저작권이 브랜드, 판매처에 있습니다. 출처 캡션을 유지하고, 영리 사이트 배포 전 각 이미지 사용 조건을 최종 확인하세요.

## 주의

- 쿠팡 파트너스 링크는 본인, 가족이 클릭해 구매하지 않습니다(자기 구매는 수수료 미지급, 정책 위반 사유).
- 이 작업 환경에서는 `link.coupang.com`, `coupang.com` 접속, fetch를 하지 않습니다.
- 모든 페이지에 대가성 문구를 상단, 하단(글)과 하단 고정 바(전 페이지)에 표시합니다.
- 개인정보(이메일, 전화번호 등)와 파트너스 ID는 이 저장소에 넣지 않습니다.
- 4호 rTG 오메가3, 5호 마그네슘은 건강기능식품이며 질병의 예방이나 치료를 위한 의약품이 아니라는 안내와 임산부, 수유부, 약 복용자 상담 문구를 본문 상단과 확인 항목에 포함합니다.
- 3호 마사지건은 의료기기가 아닌 일반 생활 용품이라는 안내와 사용 시 주의사항(뼈, 관절, 목 앞쪽, 상처, 염증 부위 금지 등)을 본문에 포함합니다.
- 1호 닭가슴살, 2호 프로틴 음료는 일반 식품이며, 사이트 정보는 의학적 조언이 아니라는 안내를 홈과 글 하단에 표시합니다.
- 이 사이트는 제품을 직접 사용해 본 후기가 아닌 2026-12-30 공개 정보 리서치입니다.
