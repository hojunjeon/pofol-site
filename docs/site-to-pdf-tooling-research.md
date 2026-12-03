# 사이트 PDF 도구 조사 및 선택

조사일: 2026-08-30  
범위: Windows에서 5개 포트폴리오 경로를 이미지와 글꼴 손실 없이 PDF로 만들고, 내용 단위로 페이지를 나누는 방법

## 결정

`Python Playwright + Chromium`을 사용한다. 현재 체크아웃은 React/Vinext가 아니라 [README](../README.md)와 [package.json](../package.json)에 적힌 Node 내장 서버 기반의 Vanilla JavaScript SPA다. [requirements-visual.txt](../requirements-visual.txt)에 Playwright가 이미 선언되어 있으므로 새 런타임이나 PDF 라이브러리를 추가할 이유가 없다. React/Vinext로 다시 전환하더라도 최종 DOM을 Chromium으로 인쇄하는 방식은 그대로 쓸 수 있다.

Playwright의 `page.pdf()`는 인쇄용 CSS를 적용하며 `@page` 크기 우선, 배경 인쇄, 접근성 태그, 문서 개요를 설정할 수 있다. 공식 Python API는 크기·여백·단위와 각 옵션을 명시한다. [Playwright `page.pdf()`](https://playwright.dev/python/docs/api/class-page#page-pdf) Playwright Python은 Windows와 Chromium을 공식 지원하고, 2026년 7월에도 새 버전이 공개됐다. [공식 저장소](https://github.com/microsoft/playwright-python) [v1.62.0 릴리스](https://github.com/microsoft/playwright-python/releases/tag/v1.62.0)

## 후보 비교

| 후보 | JavaScript SPA | 페이지 분할 | Windows·현재 저장소 | 유지보수 | 판단 |
|---|---|---|---|---|---|
| [Playwright](https://github.com/microsoft/playwright-python) | 실제 Chromium에서 실행 | `@page`, `break-*`, `page.pdf()` 옵션 | 이미 선언된 Python 의존성 재사용 | 활발함 | **선택** |
| [Puppeteer](https://github.com/puppeteer/puppeteer) | 실제 Chrome에서 실행 | Playwright와 같은 Chromium 인쇄 엔진 사용 | Node 패키지와 브라우저 설치가 새로 필요 | 활발함, [v25.9.0](https://github.com/puppeteer/puppeteer/releases/tag/puppeteer-v25.9.0) | 기능은 충분하나 중복 |
| [WeasyPrint](https://github.com/Kozea/WeasyPrint) | JavaScript와 실시간 렌더링을 지원하지 않음 | Paged Media 기능이 가장 풍부함 | Windows 실행 파일은 간단하지만 Python 연동은 MSYS2·Pango가 필요 | 활발함, [v69.0](https://github.com/Kozea/WeasyPrint/releases/tag/v69.0) | 정적 보고서용, 현재 SPA에는 부적합 |
| [wkhtmltopdf](https://github.com/wkhtmltopdf/wkhtmltopdf) | 오래된 QtWebKit 기반 | 현대 CSS와 동적 화면 충실도가 낮음 | Windows 설치 파일 제공 | 저장소가 2023년부터 읽기 전용 | 제외 |

Puppeteer는 `waitForFonts: true`를 기본값으로 두고 PDF 생성 시간 제한도 직접 설정한다. [Puppeteer PDFOptions](https://pptr.dev/api/puppeteer.pdfoptions) 새 프로젝트라면 좋은 선택이지만, 이 저장소에서는 같은 Chromium 기능을 위해 의존성을 하나 더 들이는 셈이다. Playwright에서 `document.fonts.ready`와 이미지 완료 여부를 명시적으로 확인하면 차이를 메울 수 있다.

WeasyPrint는 `@page`, 페이지 여백 상자, 이름 있는 페이지, `break-*`, `orphans`, `widows`를 폭넓게 지원한다. 반면 공식 설명대로 JavaScript와 실시간 렌더링을 하지 않는다. [WeasyPrint 렌더링 범위](https://github.com/Kozea/WeasyPrint/blob/main/docs/going_further.rst#L13-L26) Windows에서 Python 라이브러리로 쓰려면 MSYS2와 Pango 설치도 필요하다. [Windows 설치 문서](https://doc.courtbouillon.org/weasyprint/latest/first_steps.html#windows) 지금 화면을 먼저 정적 HTML로 복제하는 우회 경로는 작업량만 늘리고 브라우저와 PDF의 모양 차이를 만든다.

wkhtmltopdf의 공식 저장소는 2023년 1월부터 보관 상태이며, 안정 버전 0.12.6은 2020년에 공개됐다. [공식 다운로드](https://wkhtmltopdf.org/downloads.html) 프로젝트 상태 문서도 동적 JavaScript 사이트에는 Puppeteer 같은 최신 브라우저 도구를 권한다. [프로젝트 상태](https://wkhtmltopdf.org/status.html#recommendations)

## 페이지 분할 원칙

기본 결과물은 화면 열람용 `16:9` 가로 PDF로 잡는다. 기존 콘텐츠가 사진과 16:9 대표 이미지 중심이고 긴 웹 화면의 시각적 성격을 가장 적게 바꾸기 때문이다. 인쇄 제출이 실제 요구사항으로 확인될 때만 A4 가로판을 별도로 만든다. 한 파일을 A4에 강제로 축소하면 글자와 이미지가 동시에 작아진다.

페이지 수를 먼저 고정하지 않는다. 다음 의미 단위를 기준으로 끊고, 실제 Chromium 렌더 높이를 본 뒤 한 페이지에 들어오는 인접 단위만 합친다.

| 경로 | 권장 단위 |
|---|---|
| `/` | 소개·대표 이미지 / 작업 분야 카드 |
| `/resume` | 프로필·연락처 / 기술 역량 / 선택 프로젝트 / 학력·교육 / 수상·자격 |
| `/ai`, `/robotics`, `/autonomous-driving` | 경로 목차 / 프로젝트별 상세 소개. 각 프로젝트는 새 페이지에서 시작 |
| 프로젝트 상세 | 헤더·개요 / 사용 맥락·대표 이미지 / 핵심 결정 / 전개 모듈 / 기술 스택 |

제목과 첫 문단, 이미지와 캡션, 카드 하나는 같은 페이지에 둔다. 프로젝트 전체처럼 한 페이지보다 큰 상위 컨테이너에는 `break-inside: avoid`를 주지 않는다. 이 속성을 큰 영역에 걸면 빈 공간이 늘거나 브라우저가 규칙을 무시한다. CSS Fragmentation 규격은 `break-before`, `break-after`, `break-inside`, `orphans`, `widows`로 강제·회피 분할을 제어한다. [W3C CSS Fragmentation](https://www.w3.org/TR/css-break-3/) `@page size`에는 두 개의 길이를 지정할 수 있다. [W3C CSS Paged Media](https://www.w3.org/TR/css-page-3/#page-size-prop)

초기 인쇄 규칙은 아래 정도면 충분하다. 실제 분할 클래스는 렌더된 페이지를 보며 필요한 곳에만 추가한다.

```css
@media print {
  @page { size: 16in 9in; margin: 0; }

  html, body {
    print-color-adjust: exact;
    -webkit-print-color-adjust: exact;
  }

  .site-header, .site-footer, .mobile-menu-button, .related-section {
    display: none !important;
  }

  .project-paper { break-before: page; }
  h1, h2, h3, .resume-section-heading { break-after: avoid-page; }
  figure, .project-index-card, .resume-project, .card-soft {
    break-inside: avoid-page;
  }
  p { orphans: 3; widows: 3; }
  img { max-width: 100%; object-fit: contain; }
}
```

이미지를 잘라 맞추지 말고 한 페이지 안에서 `contain`으로 축소한다. 글자를 줄여 억지로 한 페이지에 넣지 않는다. 본문 가독성이 떨어지면 페이지를 한 장 늘리는 편이 낫다. 표지와 본문에는 같은 좌우 안전 여백을 유지하고, 웹 탐색용 메뉴·CTA·고정 헤더는 PDF에서 숨긴다.

## 최소 생성·검증 흐름

1. `npm run dev`로 현재 사이트를 띄우고 5개 경로를 각각 연다.
2. 각 경로에서 `document.fonts.ready`를 기다린다. 지연 로딩 이미지가 모두 요청되도록 끝까지 스크롤한 뒤 모든 `img`의 `complete`와 `naturalWidth > 0`을 확인한다. `networkidle`만으로 완료를 판정하지 않는다. Playwright도 `networkidle` 대기를 권장하지 않는다. [로드 상태 문서](https://playwright.dev/python/docs/api/class-page#page-wait-for-load-state)
3. 오류가 없을 때 아래 옵션으로 경로별 PDF를 만든다. `format`은 `width`·`height`보다 우선하므로 함께 지정하지 않는다.

```python
page.pdf(
    path=output_path,
    width="16in",
    height="9in",
    print_background=True,
    prefer_css_page_size=True,
    tagged=True,
    outline=True,
)
```

4. 생성한 PDF의 모든 페이지를 PNG로 렌더링해 한눈에 보는 페이지 모음 이미지를 만든다. 빈 페이지, 잘린 문장, 분리된 제목·본문, 잘린 이미지, 너무 작은 글자를 실제 PDF 기준으로 검사한다. 원본 전체 길이 확인에는 Playwright의 단일 full-page 캡처를 쓰면 된다. [공식 스크린샷 문서](https://playwright.dev/python/docs/screenshots#full-page-screenshots)

최종 전달물은 5개 PDF다. 전체 화면 PNG와 검사 로그는 검증 자료로만 남긴다.
