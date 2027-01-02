# 🎮 dive do 미니게임 아케이드 (`thejmh/mini-games`)

> AI로 하루 1스텝씩 만든 HTML5 미니게임을 한 곳에 모은 아케이드 허브입니다.
> **바로가기: <https://thejmh.github.io/mini-games/>**

설치 없이, 폰·PC 브라우저에서 바로 플레이합니다. 외부 라이브러리·CDN·폰트 요청은 0개(전부 자체 포함).

## 폴더 구조

| 경로 | 게임 | 상태 | 원본 저장소 |
| --- | --- | --- | --- |
| `/` (`index.html`) | 아케이드 허브 (이 페이지) | 공개 | `thejmh/mini-games` |
| `/haryu-life/` | 《하류인생》 — B급 손바닥 패링 | **Day 1~4 공개** (`index.html` → Day 4) | `thejmh/haryu-life` |
| `/space-cat/` | 《우주 고양이 택배 대모험》 — 우주 아케이드 | **Day 2~5 공개 (Day 5 FINAL)** | `thejmh/spacecatdelivery` |
| `/subway-seat/` | 《퇴근길 지하철 자리 사수전》 — 7석 열차 눈치·순발력 아케이드 | **Day 1~5 공개 (Day 5 FINAL · 완결)** (`index.html` → Day 5) | `work/subway-seat` |
| `/animal-jam/` | 《꼬마야 비켜 줄게!》 — 6×6 구아슈 돌담 슬라이딩 탈출 퍼즐 | **Day 1 공개** (`day1.html` + `assets_v3/`) | `work/animal-jam` |

### /subway-seat/

- 《퇴근길 지하철 자리 사수전》 — 퇴근길 2호선 7석 열차, 하차 시그널(지퍼·이어폰·폰·들썩)을 읽고 문이 열리기 전 0.3초 안에 빈자리에 착석하는 B급 아케이드.
- **Day 1 공개**: <https://thejmh.github.io/mini-games/subway-seat/day1.html> · 커버 `subway-seat/assets/cover-day1.jpg`
- **Day 2 공개**: <https://thejmh.github.io/mini-games/subway-seat/day2.html> · 페이크 장인 낚시 & 양보 보너스 · 커버 `subway-seat/assets/cover-day2.jpg`
- **Day 3 공개**: <https://thejmh.github.io/mini-games/subway-seat/day3.html> · 빌런 3종(백팩러·스피드 할머니·통화러) & 엉덩방아 · 랜딩 `subway-seat/` → `day3.html` 리다이렉트 · 커버 `subway-seat/assets/cover-day3.jpg`
- **Day 4 공개**: <https://thejmh.github.io/mini-games/subway-seat/day4.html> · 급정거·환승 러시 & 최고 점수 저장 · 랜딩 `subway-seat/` → `day4.html` 리다이렉트 · 커버 `subway-seat/assets/cover-day4.jpg`
- **Day 5 FINAL 공개**: <https://thejmh.github.io/mini-games/subway-seat/day5.html> · 지하철 안내방송 & 종점 완주 · 랜딩 `subway-seat/` → `day5.html` 리다이렉트 · 커버 `subway-seat/assets/cover-day5.jpg` — **Day 1~5 완결 플레이 가능**
- **Day 1 쇼츠**: <https://youtube.com/shorts/HKFMkA7KSDQ> (채널 `dive do`, 2026-12-28 공개)
- **Day 2 쇼츠**: <https://youtube.com/shorts/tbpYb5mm_hk> (채널 `dive do`, 2026-12-29 공개)
- **Day 3 쇼츠**: <https://youtube.com/shorts/Qrlhh_aTx68> (채널 `dive do`, 2026-12-30 공개)
- **Day 4 쇼츠**: <https://youtube.com/shorts/CjbLQYBG0qs> (채널 `dive do`, 2026-12-31 공개)
- **Day 5 FINAL 쇼츠**: <https://youtube.com/shorts/e_Up7pMJD6Q> (채널 `dive do`, 2027-01-01 공개) — 시리즈 완결 (Day 1~5)
- 새 Day 공개 시: `cp work/subway-seat/dayN.html work/mini-games/subway-seat/` → `subway-seat/index.html`의 리다이렉트를 `dayN.html`로 변경 → 허브 카드 칩에 `Day N` 추가 → `main`·`gh-pages` 푸시.

### /animal-jam/

- 《꼬마야 비켜 줄게!》 — 6×6 구아슈 동화 정원 돌담 마당에서 동물들만 가로·세로로 밀어, 빨간 우비 꼬마가 2행 열린 돌담 출구 밖으로 걸어 나갈 길을 만드는 슬라이딩 탈출 퍼즐.
- **Day 1 공개**: <https://thejmh.github.io/mini-games/animal-jam/day1.html> · 뮤즈 화풍 탄생(잉크+구아슈) · 열린 돌담 출구 · 바닥색/가동범위 점선 · 숨쉬기 & 스텝 모션 · 4스테이지(PAR 3·5·7·8) · `?demo=1` 자동 시연 · 커버 `assets/covers/animal-jam-day1.jpg`
- **Day 1 쇼츠**: <https://youtube.com/shorts/dhWeEXcuDWo> (채널 `dive do`, 2027-01-02 공개)
- 구성 파일: `animal-jam/day1.html` + `animal-jam/assets_v3/` (WebP 12개, 상대 경로 `assets_v3/...` 참조 — 폴더 구조 유지 필수)
- 새 Day 공개 시: `cp work/animal-jam/dayN-release/index.html work/mini-games/animal-jam/dayN.html` → `cp work/animal-jam/dayN-release/assets_v3/*.webp work/mini-games/animal-jam/assets_v3/` → 허브 카드 칩에 `Day N` 추가 → `main`·`gh-pages` 푸시.

## 기존 저장소와의 관계

- `thejmh/spacecatdelivery`, `thejmh/haryu-life` 저장소는 **그대로 둡니다(수정·삭제 없음).**
  - 이미 공개된 유튜브 쇼츠 설명·블로그(fpo24) 글의 `https://thejmh.github.io/haryu-life/...`, `https://thejmh.github.io/spacecatdelivery/...` 링크가 계속 살아 있게 하기 위함입니다.
- 이 저장소의 게임 파일들은 위 원본에서 **복사해 온 스냅샷**입니다. 원본과 별개로 동작하며, 아래처럼 맞춰 줍니다.

## 새 회차(Day)가 나왔을 때 맞추는 법

```bash
# 예: 《하류인생》 Day 5 공개 후 (원본 저장소를 읽기 전용으로 받아서 복사)
git clone --depth 1 https://github.com/thejmh/haryu-life.git /tmp/haryu-life
cp /tmp/haryu-life/day5.html work/mini-games/haryu-life/
cp /tmp/haryu-life/index.html work/mini-games/haryu-life/index.html
# → work/mini-games/index.html 의 해당 카드 칩에 Day 5 추가
```

## 로컬 미리보기

```bash
cd work/mini-games
python3 -m http.server 8765   # → http://localhost:8765/
```

## 배포 (GitHub Pages)

- `main` 브랜치: 소스 (이 README, 허브, 게임 사본)
- `gh-pages` 브랜치: 정적 사이트 루트 그대로 (`main`과 같은 트리)
- Pages 설정: `gh-pages` 브랜치 `/` 루트, legacy 빌드 (기존 `spacecatdelivery`·`haryu-life` 저장소와 동일)
- `.nojekyll` 포함 → Jekyll 처리 없이 그대로 서빙

```bash
git push -u origin main
git push origin gh-pages
gh api -X POST repos/thejmh/mini-games/pages -f source[branch]=gh-pages -f source[path]=/
```
