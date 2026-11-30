# 나두AI 비서실 · NADOOAI Office

나두AI(NADOOAI) 채널 현황판 — 모바일 홈 화면에 추가해 쓰는 PWA 스타일 대시보드.

- 저장소: https://github.com/minju79/NADOOAI (public)
- 배포(예정): GitHub Pages → https://minju79.github.io/NADOOAI/
- 구성: 네이버 블로그(nadoo-ai) · 티스토리(realtaxnote) · 스레드(@modenai_realty) · 당근 비즈프로필

## 처음 한 번만: Pages 켜기

저장소 Settings → Pages → Source `Deploy from a branch` → Branch `main` · 폴더 `/ (root)` → Save.
30~60초 뒤 위 주소가 열립니다. (Pickle의 GitHub 앱에는 Pages 활성화 권한이 없어 대신 켤 수 없습니다.)

## 공개 범위

이 저장소는 공개(public)입니다. 고객 개인정보, 전화번호, 매출·계좌, 비밀번호, 내부 메모 원문은 넣지 않습니다.
채널별 발행/대기 건수와 공개 가능한 일정·할 일 요약만 싣습니다.

## 갱신 방법

1. `index.html`의 `DATA` 객체 수정 (`live`, `updated`, `briefing`, `stats`, `channels`, `schedule`, `checks`)
2. `git add -A && git commit -m "update snapshot" && git push`
3. Pages가 자동으로 다시 배포합니다 (30~60초).

## 파일

- `index.html` — 화면 전체 (스타일·스크립트 포함, 외부 의존 없음)
- `assets/chaltteok-office.png` — 히어로 배너 · 파비콘
- `assets/icon-192.png`, `icon-512.png`, `apple-touch-icon.png` — 홈 화면 아이콘
- `manifest.webmanifest` — PWA 설정
