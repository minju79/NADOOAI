# 나두AI 비서실 · NADOOAI Office

나두AI(NADOOAI) 채널 현황판 — 모바일 홈 화면에 추가해 쓰는 PWA 스타일 대시보드.

- 배포: GitHub Pages (public) → https://minju79.github.io/nadooai-office/
- 구성: 네이버 블로그(nadoo-ai) · 티스토리(realtaxnote) · 스레드(@modenai_realty) · 당근 비즈프로필
- 데이터는 `index.html` 안의 `DATA` 객체 하나에 모여 있습니다. 여기를 고치면 화면 전체가 갱신됩니다.

## 공개 범위

이 저장소는 공개(public)입니다. 고객 개인정보, 전화번호, 매출·계좌, 비밀번호, 내부 메모 원문은 넣지 않습니다.
채널별 발행/대기 건수와 공개 가능한 일정·할 일 요약만 싣습니다.

## 갱신 방법

1. `index.html`의 `DATA` 수정 (`live`, `updated`, `briefing`, `stats`, `channels`, `schedule`, `checks`)
2. `git add -A && git commit -m "update snapshot" && git push`
3. GitHub Pages가 30~60초 안에 반영합니다.
