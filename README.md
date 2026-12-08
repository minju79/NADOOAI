# 나두AI 비서실 · NADOOAI Office

나두AI(NADOOAI) 채널 현황판 — 모바일 홈 화면에 추가해 쓰는 PWA 스타일 대시보드.

- 저장소: https://github.com/minju79/NADOOAI (public)
- 배포: GitHub Pages → https://minju79.github.io/NADOOAI/
- 구성: 네이버 블로그(nadoo-ai) · 티스토리(realtaxnote) · 스레드(@modenai_realty) · 당근 비즈프로필

## 화면

- **홈** — 3D 아이소메트릭 비서실 히어로(찰떡) + 오늘 한 줄 브리핑 + 핵심 칩 + 지표 4개 + 채널 카드 4개(자세히 보기 아코디언) + 다가오는 일정
- **일정** — 마감·약속 전체 목록
- **체크** — 오늘 할 일 체크리스트 (상태는 기기 `localStorage`에만 저장)
- PC 넓은 화면과 모바일(390×844) 모두 대응하는 반응형 레이아웃

## 공개 범위

이 저장소는 공개(public)입니다. 고객 개인정보, 전화번호, 매출·계좌, 비밀번호, 내부 메모 원문은 넣지 않습니다.
채널별 발행/대기 건수와 공개 가능한 일정·할 일 요약만 싣습니다.

## 갱신 방법

1. `index.html`의 `// === AUTO-UPDATE DATA START ===` ~ `// === AUTO-UPDATE DATA END ===` 사이 `DATA` 객체만 수정
   (`live`, `updated`, `briefing`, `stats`, `channels`, `schedule`, `checks`)
2. `git add -A && git commit -m "update snapshot" && git push`
3. Pages가 자동으로 다시 배포합니다 (30~60초)

> 히어로 칩(가동 채널·오늘 발행·임시저장)과 상단 날짜는 `stats[0..2]`와 `live`에서 자동 계산됩니다.
> 날짜는 `live`를 `YYYY.MM.DD` 형식으로 넣으면 요일까지 자동으로 바뀝니다.

## 파일

- `index.html` — 화면 전체 (스타일·스크립트 포함, 외부 의존 없음)
- `assets/nadoo-clover-3d.jpg` — 비서실 마스코트(연두색 클로버 3D 캐릭터) 히어로 이미지 (1086×1448)
- `assets/chaltteok-office-3d.png` — 이전 히어로 이미지 (3D 아이소메트릭 비서실, 1400×876 · 보관용)
- `assets/chaltteok-office.png` — 그 이전 히어로 이미지 (보관용)
- `assets/avatar-96.png` — 상단 로고(연두색 클로버 정사각 아이콘, 192×192)
- `assets/chaltteok-avatar.png` — 브리핑 카드의 찰떡 아바타 (이전 상단 로고, 보관용)
- `assets/icon-192.png`, `icon-512.png`, `apple-touch-icon.png` — 홈 화면·파비콘 아이콘 (클로버 로고에서 생성)
- `manifest.webmanifest` — PWA 설정
