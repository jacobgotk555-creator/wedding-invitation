# 💌 박지수 ♥ 이유진 — 모바일 결혼 알림장

GitHub Pages에 그대로 올리면 바로 열리는 정적 페이지입니다. (빌드·설치 필요 없음)
흰 배경 + 인생네컷 각진 소프트 차콜(그레이스케일) 박스 무드 + 최상단 히어로 영상 + 달력·갤러리·계좌·BGM 버튼 구성입니다.

## 폴더 구성

```
wedding-invitation/
├── index.html          # 페이지 전체 (HTML + CSS + JS 포함)
├── hero.mp4            # 최상단 히어로 영상 (720x1280, 6초, 약 1.9MB, 무음)
├── .nojekyll           # GitHub Pages에서 Jekyll 처리 건너뛰기
├── README.md           # 이 문서 (배포·수정 안내)
├── images/
│   ├── README.md       # 사진 올리는 방법 안내
│   ├── poster-v2.jpg      # og:image / 히어로 영상 첫 화면 (1200×630)
│   ├── kakao-card-v2.jpg  # 카카오톡 공유 카드 썸네일 (800×800 정사각)
│   ├── monogram.png       # 맺음말 투명 모노그램 (360×359, 알파 PNG)
│   └── (01.jpg ~ 07.jpg 를 여기에 올리면 갤러리에 바로 표시)
└── music/
    ├── README.md       # 배경음악 올리는 방법 안내
    └── (bgm.mp3 를 여기에 올리면 BGM 버튼이 바로 재생)
```

## 배포 주소 (GitHub Pages)

- 청첩장: `https://jacobgotk555-creator.github.io/wedding-invitation/`
- 저장소: `https://github.com/jacobgotk555-creator/wedding-invitation` (**Public**)
- 배포 브랜치: **`gh-pages`** / `/ (root)` — GitHub Pages가 이 브랜치를 보고 배포합니다.
- `main` 브랜치에는 같은 내용의 원본 사본이 있습니다. (사이트에는 반영되지 않음)

> ✏️ 수정할 때: GitHub 웹에서 저장소에 들어가 왼쪽 위 브랜치를 **`gh-pages`**로 바꾼 뒤 파일을 고치거나 올리면 1~2분 안에 사이트에 반영됩니다.
> (`main`만 고치면 사이트에 반영되지 않아요.)

## 카카오톡 미리보기 주소 (설정 완료)

`index.html` 맨 위 head 안의 아래 값들은 실제 주소로 설정돼 있습니다.

- `og:url` → `https://jacobgotk555-creator.github.io/wedding-invitation/`
- `og:image` → `https://jacobgotk555-creator.github.io/wedding-invitation/images/poster-v2.jpg`
- `twitter:image` → 위와 동일

> 카카오톡에 링크를 붙였을 때 제목·설명·사진(썸네일)이 뜨려면 `images/poster-v2.jpg` 파일이 올라가 있어야 합니다.

## 카카오톡 공유 카드 (Kakao JS SDK v2)

- 하단 카카오톡 아이콘 버튼은 Kakao JS SDK v2(`kakao.min.js`)로 카카오톡 공유 카드(feed)를 띄웁니다.
- JavaScript 키: `a9eecf40a56e163a7657903637444b7b` (카카오 디벨로퍼스 앱 ID `1704899`, `index.html`의 `KAKAO_JS_KEY` 변수)
- 카드 사진: `images/kakao-card-v2.jpg` (800×800 정사각 JPEG) — 사진을 바꾸면 카카오톡 CDN 캐시를 피하도록 파일 이름의 버전(`-v2` → `-v3`)을 올리고 `index.html`의 `SHARE_IMAGE`도 같이 바꿔 주세요.
- 카드 문구: `박지수♥이유진` / `결혼합니다.` / 버튼 `모바일 알림장 보기` → `https://jacobgotk555-creator.github.io/wedding-invitation/`

## 페이지 구성 (위에서부터)

1. **히어로** — `hero.mp4` 영상(자동재생·무음·반복, 9:16 온전한 비율 그대로, 각진 블랙 프레임). 하트 효과·이름 캡션 없이 영상 바로 아래에 신랑·신부 부모님 칸이 이어집니다.
2. **신랑 · 신부** — 두 칸으로 나눠 `신랑 / 박성오 ♥ 김형옥의 / 차남 박지수` 와 `신부 / 이승희 ♥ 안애경의 / 장녀 이유진` (`의`는 부모님 성함 줄 오른쪽 끝에 붙고, `차남`, `장녀`는 작은 회색 `#B8BAC0`).
3. **인사말** — `결혼합니다.` / (빈 줄) / `요란하지 않게, 저희답게 시작하려 합니다.` / `식은 올리지 않기로 했지만, 고마운 분들께 소식만큼은 직접 전하고 싶었습니다.` 글씨는 인사말·맺음말 공통 본문 스타일 `clamp(13.5px, 3.6vw, 14.5px)`, `line-height: 1.9`, `letter-spacing: -.005em`, `font-weight: 400`.
4. **달력** — 맨 위에 작은 회색 글씨 `부부가 된 날`(12px, `#B8BAC0`, `letter-spacing: .14em`), 그 아래 `2026년 12월`(`clamp(13px, 3.55vw, 15px)`) 달력(일~토, 일요일 밝은 포인트). 25일은 작은 하트·흰 사각 박스 없이 흰색 SVG 하트(`#F5F3EE`) 안에 어두운 숫자 `25`가 들어가며, 숫자는 하트 영역 중심(무게중심)에 맞춰 `translateY(-1.7px)`로 위치를 잡습니다.
5. **갤러리** — 위에 큰 사진(4:5, 각진 모서리, `1px solid rgba(255,255,255,0.22)` 실선 프레임, 좌우 스와이프·화살표) + 아래 60px 정사각 썸네일 7칸(가로 스크롤, 선택된 칸은 화이트 테두리). 사진을 누르면 라이트박스로 크게 보기(캡션 없이 사진만).
6. **마음 전하실 곳 (3단 아코디언)** — `마음을 전하고 싶다는 분들이 계셔서 조심스럽게 남겨 둡니다.` / `축하해 주시는 것만으로 충분하니 부담 갖지 않으셨으면 합니다.` (각 1줄, 정확히 2줄 고정 — `clamp(9px, 3.05vw, 12.5px)`, `white-space: nowrap`, 좌우 여백 12px) 메인 버튼 → `신랑` / `신부` → 3명씩 인물 버튼(`신랑`, `혼주 부`, `혼주 모` 명칭은 12px 연회색 `#B8BAC0`, 이름은 15px 오프화이트 `#F5F3EE`) → 계좌 플레이스홀더 + 복사 아이콘 버튼. 모든 구분선은 실선.
7. **맺음말** — `보내주시는 축하의 마음, 오래오래 기억하겠습니다.` / `저희 두 사람의 결혼 소식을 함께 기뻐해 주셔서 감사합니다.` (인사말과 같은 공통 본문 스타일) + 투명 배경 모노그램 `images/monogram.png` (54px) + `신랑 박지수 ♥ 신부 이유진 올림` (`신랑`, `신부`, `올림`은 12px 연회색 `#B8BAC0`, `박지수`, `이유진`, `♥`는 본문 크기 `#F5F3EE`).
8. **공유 (별도 카드)** — 카카오톡 공유 · 링크 복사 아이콘 버튼 2개(다크 모노크롬, 각진 사각 버튼, 글자 없음).
9. **BGM 버튼** — 화면 아래 가운데 고정된 다크 버튼 `♡ BGM OFF / ♥ BGM ON`.
10. **저장 방지** — 우클릭·길게 누르기·드래그 차단, 이미지/영상 위 투명 보호 레이어, `@media print { body { display: none !important; } }` 인쇄 차단, `Ctrl/Cmd+P`·`Ctrl/Cmd+S`·`PrintScreen` 키 입력 시 `.screen-guard`로 일시 화면 가림. 단 갤러리 탭·스와이프, 아코디언·복사 버튼은 정상 동작.
11. **모션** — 페이지 첫 로딩 1.6초 페이드인. 스크롤 시 화면 밖으로 나간 섹션은 숨고, 내릴 땐 아래에서(+34px), 올릴 땐 위에서(−34px) 나타납니다.

## 히어로 영상 바꾸기

- `hero.mp4` 파일을 교체하면 최상단 영상이 바뀝니다. (세로 9:16, H.264/YUV420P, 25MB 이하 권장, 무음)
- `<video>` 태그에 `autoplay muted loop playsinline`이 걸려 있어 휴대폰에서도 자동으로 반복 재생됩니다.
- `images/poster-v2.jpg`는 영상이 로딩되기 전/자동재생이 막혔을 때 보이는 정지 화면입니다. 영상의 대표 장면으로 함께 바꿔 주세요.
- 영상 변환 예시: `ffmpeg -i 원본.mp4 -an -c:v libx264 -pix_fmt yuv420p -movflags +faststart hero.mp4`

## 갤러리 사진 넣기

`images/` 폴더에 `01.jpg` ~ `07.jpg` 를 넣으면 큰 사진과 썸네일에 바로 나타납니다. (자세한 내용은 `images/README.md`)

- 사진이 없을 땐 깨진 이미지 대신 다크 빈 프레임("사진을 추가해 주세요")이 보입니다.
- `jpg` 대신 `jpeg`, `png`, `webp`, `JPG`, `PNG` 확장자도 순서대로 자동으로 찾습니다.
- 큰 사진 영역은 4:5 비율이라 세로 사진(예: 1080×1350)을 권장합니다. 썸네일은 정사각형으로 잘려 보입니다.

## 계좌번호 입력 (마음 전하실 곳)

`index.html`에서 `은행명 000-0000-0000` 을 찾아 실제 계좌로 바꿔 주세요. (6군데)

1. **신랑 박지수**
2. **혼주 부 박성오**
3. **혼주 모 김형옥**
4. **신부 이유진**
5. **혼주 부 이승희**
6. **혼주 모 안애경**

예: `국민은행 123456-78-901234`. 텍스트만 바꾸면 옆의 복사(아이콘) 버튼이 바뀐 계좌번호를 그대로 복사하고 `계좌번호가 복사됐어요` 토스트를 띄웁니다.
아직 `은행명 000-0000-0000` 플레이스홀더 그대로라면 복사하지 않고 `계좌 정보를 준비 중이에요` 안내만 띄웁니다.

## 배경음악 넣기

`music/bgm.mp3` 파일을 올리면 아래처럼 동작합니다. (자세한 내용은 `music/README.md`)

- 페이지에 들어오면 바로 재생을 시도하고, 브라우저가 자동재생을 막으면 **화면 첫 터치 때** 시작됩니다.
- 볼륨은 0에서 0.55까지 약 1.8초 동안 서서히 올라가고, 반복 재생됩니다.
- 다른 앱으로 나가면 멈추고 돌아오면 이어서 재생됩니다.
- `♥ BGM ON` 상태에서 버튼을 누르면 꺼지고(`♡ BGM OFF`), 그 뒤에는 화면을 눌러도 저절로 다시 켜지지 않습니다.
- 파일이 없으면 버튼을 눌렀을 때 `아직 음악이 준비되지 않았어요` 안내 토스트만 표시됩니다.

## 문구·날짜 바꾸기

`index.html` 안의 텍스트를 직접 수정하면 됩니다.

- 신랑·신부 이름/부모님: `<div class="card family-card">`
- 인사말: `<div class="card greeting-card">` 안의 문단
- 달력 제목·날짜: `.cal-title`, `.cal-head`
- 맺음말: `.closing-msg`, `.closing-monogram`, `.closing-sign`
- 카카오톡 공유 제목/설명: head 안의 `og:title`, `og:description`

## 구현 메모

- **색감**: 흰 배경(`#FFFFFF`) 위에 인생네컷 각진 소프트 차콜/그레이스케일 박스 — 카드 `#34363A`, 보조 패널 `#2C2E32`, 미디어·스테이지 `#282A2D` + 오프화이트(`#F5F3EE`) + 보조 텍스트(`#D9D6D0`) + 그레이(`#B8BAC0`) + `rgba(255,255,255,0.22)` 실선 헤어라인 보더. 박스 모서리는 모두 각지고(`border-radius: 0`), 박스 사이 여백은 `12px`(360px 이하 `10px`)으로 일정합니다. 강조색은 오프화이트 하나만 씁니다.
- **글꼴**: 한글 `Gowun Dodum`, 영문 필기체 `Great Vibes` (Google Fonts).
- **레이아웃**: 모바일은 한 줄 전체 폭, PC(640px 이상)에서는 가운데 440px 세로 한 줄 중앙 정렬 + 옅은 그림자. `html, body`에 `overflow-x: clip`을 걸어 좌우 흔들림을 막았습니다.
- **계좌 아코디언**: `<details>` 대신 `button` + JS로 중첩된 패널을 각각 `grid-template-rows: 0fr → 1fr`로 전환합니다. `aria-expanded`, `aria-controls`도 함께 바뀝니다.
- **라이트박스**: 큰 사진을 누르면 캡션 없이 사진만 크게 보기. 좌우 버튼·키보드(←/→/Esc)·스와이프 지원.
- **저장 방지**: `user-select: none`, `-webkit-touch-callout: none`, `oncontextmenu`/`contextmenu`·`dragstart` 차단, 미디어 위 `.media-shield` 레이어, `<video controlsList="nodownload noplaybackrate" disablePictureInPicture>`, 인쇄용 `@media print` 숨김, `Ctrl/Cmd+P`·`Ctrl/Cmd+S`·`PrintScreen` 키 차단 및 `.screen-guard` 화면 가림.
- **개인정보**: 계좌번호는 플레이스홀더 상태입니다.
