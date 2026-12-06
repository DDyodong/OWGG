# OWGG | 오버워치 메타 대시보드

오버워치 공식 영웅 통계를 수집하여 티어·맵별 승률, 픽률, 밴률을 비교하고, 자체 점수 산식을 통해 추천 영웅과 메타 변화를 확인할 수 있는 개인 프로젝트입니다.

![OWGG 메인 화면](docs/owgg-home.png)

## 주요 기능

- **영웅 추천** — 최근 통계를 바탕으로 돌격·공격·지원 역할별 추천 영웅을 제공합니다.
- **영웅 통계** — 티어와 역할에 따른 승률·픽률·밴률을 비교하고 지표별 순위를 조회합니다.
- **맵별 분석** — 맵과 티어에 따라 영웅별 통계를 비교합니다.
- **메타 지수** — 수집 시점별 영웅의 메타 점수 변화를 그래프로 시각화합니다.

## 점수 계산 방식

| 지표 | 계산 방식 |
| --- | --- |
| 추천 점수 | 승률 45%, 밴률로 보정한 픽률 42%, 상한을 적용한 밴률 4%, 최근 상승 추세 13%를 가중 합산합니다. 낮은 승률과 과도한 밴률에는 감점을 적용합니다. |
| 메타 지수 | 150점을 기준으로 50% 대비 승률, 픽률, 밴률, 직전 수집 시점 대비 변화량을 반영합니다. 픽률이 낮은 영웅은 승률의 영향력을 줄이고 별도 감점을 적용하며, 최종 점수는 0~300점으로 제한합니다. |

두 점수는 영웅의 상대적인 경향을 비교하기 위해 설계한 자체 지표입니다. 공식 랭킹 및 승리 확률과는 산식이 다르며, 각 가중치와 보정 로직은 [stats.js](server/routes/stats.js)에서 확인할 수 있습니다.

## 데이터 처리 및 기술 스택

공식 영웅 통계 페이지 → Python 수집기 → SQLite 저장 → Express REST API → React 대시보드

7개 티어와 31개 맵의 통계 데이터를 조건별로 수집하고, 수집 완료 상태를 기록하여 중단 후 재실행 시 완료된 조건을 건너뜁니다.

- Frontend: React, Vite
- Backend: Node.js, Express
- Database: SQLite
- Data collection: Python, Playwright

## 실행 방법

Node.js와 npm이 필요합니다. 저장소에 포함된 `db.sqlite`의 기존 데이터를 활용해 바로 실행할 수 있습니다.

```bash
npm install
npm run build
npm start
```

브라우저에서 http://localhost:3000 에 접속합니다. 개발 모드에서는 `npm run dev`를 실행하고 http://localhost:5173 에 접속합니다.

새 데이터를 수집하려면 Python 3.x 환경에서 아래 명령을 실행합니다.

```bash
python -m pip install playwright
python -m playwright install chromium
cd crawler
python main.py
```

