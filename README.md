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
| `/subway-seat/` | 《퇴근길 지하철 자리 사수전》 | **예약 경로 — 미공개** | `work/subway-seat` |

### /subway-seat/ (예약 경로)

- Day 1~5 공개 일정: **2026-12-28 ~ 2027-01-01, 매일 09:00 KST** (쇼츠 공개와 동시에).
- 그 전까지 이 폴더에는 **아무 파일도 올리지 않습니다.** 허브에는 `COMING SOON · 12/28 09:00` 비활성 카드만 있습니다.
- 공개 시작 후: `subway-seat/index.html`, `day1.html`…`dayN.html`, `assets/`를 이 경로에 복사하고 허브 카드의 `is-soon`을 떼고 링크를 켭니다.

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
