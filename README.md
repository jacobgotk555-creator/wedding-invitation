# 💌 박지수 ♥ 이유진 — 모바일 결혼 알림장

GitHub Pages에 그대로 올리면 바로 열리는 정적 페이지입니다. (빌드·설치 필요 없음)

## 폴더 구성

```
wedding-invitation/
├── index.html          # 페이지 전체 (HTML + CSS + JS 포함)
├── .nojekyll           # GitHub Pages에서 Jekyll 처리 건너뛰기
├── README.md           # 이 문서 (배포·수정 안내)
└── images/
    ├── README.md       # 사진 올리는 방법 안내
    └── (main.jpg, 01.jpg ~ 06.jpg 를 여기에 올리면 바로 표시)
```

## 배포 주소 (GitHub Pages)

- 청첩장: `https://jacobgotk555-creator.github.io/wedding-invitation/`
- 저장소: `https://github.com/jacobgotk555-creator/wedding-invitation` (**Public**)
- 배포 브랜치: **`gh-pages`** / `/ (root)` — GitHub Pages가 이 브랜치를 보고 배포합니다.
- `main` 브랜치에는 같은 내용의 원본 사본이 있습니다. (사이트에는 반영되지 않음)

> ✏️ 수정할 때: GitHub 웹에서 저장소에 들어가 왼쪽 위 브랜치를 **`gh-pages`**로 바꾼 뒤 파일을 고치거나 올리면 1~2분 안에 사이트에 반영됩니다.
> (`main`만 고치면 사이트에 반영되지 않아요.)

## 카카오톡 미리보기 주소 (설정 완료)

`index.html` 맨 위 head 안의 아래 3곳은 실제 주소로 이미 설정돼 있습니다.

- `og:url` → `https://jacobgotk555-creator.github.io/wedding-invitation/`
- `og:image` → `https://jacobgotk555-creator.github.io/wedding-invitation/images/main.jpg`
- `twitter:image` → 위와 동일

> 카카오톡에 링크를 붙였을 때 제목·설명·사진(썸네일)이 뜨려면 `images/main.jpg` 사진이 올라가 있어야 합니다.

## 계좌번호 입력 (마음 전하실 곳)

`index.html`에서 `은행명 계좌번호 (예금주)` 를 찾아 실제 계좌로 바꿔 주세요. (2군데)

1. **신랑측 박지수** — 예: `국민은행 123456-78-901234 (박지수)`
2. **신부측 이유진** — 예: `카카오뱅크 3333-00-0000000 (이유진)`

텍스트만 바꾸면 옆의 **[복사]** 버튼이 바뀐 계좌번호를 그대로 복사하고 "복사됨" 표시와 토스트를 띄웁니다.
특정 측 계좌가 필요 없으면 해당 `.account-row` 블록을 지우면 됩니다.

## 문구·날짜 바꾸기

`index.html` 안의 텍스트를 직접 수정하면 됩니다.

- 이름: `<h1 class="hero-names">` (박지수 ♥ 이유진)
- 날짜: `<p class="hero-date">` (2026년 12월 25일 (금))
- 인사말: `<section class="card greeting">` 안의 문단
- 푸터 문구: `<footer class="footer">`
- 카카오톡 공유 제목/설명: head 안의 `og:title`, `og:description`

## 구현 메모

- **사진 빈 칸 처리**: `images/main.jpg`, `images/01.jpg`~`06.jpg`가 없으면 깨진 이미지 대신
  "사진을 추가해 주세요" 빈 프레임이 보입니다. 사진이 있으면 자동으로 뜨고, 없으면
  `jpeg → png → webp → JPG → PNG` 확장자까지 자동으로 찾아봅니다.
- **확대 보기(라이트박스)**: 사진을 누르면 크게 보기. 좌우 버튼·키보드(←/→/Esc)·스와이프 지원.
- **계좌 아코디언**: "마음 전하실 곳" 버튼을 누르면 펼쳐지고, `[복사]` 버튼 + 완료 토스트.
- **공유**: `[청첩장 링크 복사]` 버튼, 지원 기기에서는 `[다른 앱으로 공유하기]`(Web Share API)도 표시.
- **개인정보**: 계좌번호·전화번호·주소· RSVP/오시는 길 없음. (알림장 성격에 맞게 제외)
