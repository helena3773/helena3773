# Jungin Seo · 서정인

**Quantitative Equity Research · Factor Investing · Data Pipelines · AI-assisted Research**<br>
Sogang University — Business Administration · Computer Science & Engineering · QUANTIFI Vice President

---

## About

한국 주식시장에서 팩터 전략을 설계하고 검증하는 퀀트 리서치를 하고 있습니다.
수익률보다 **그 성과가 실제로 재현 가능한가**를 먼저 따집니다. 미래정보 없는 데이터, 현실적인 거래비용과 유동성 제약, IS/OOS 분리, 그리고 잘 안 된 결과까지 기록하는 것을 원칙으로 합니다.
데이터 수집부터 백테스트까지의 반복 작업은 Python 파이프라인으로 자동화하고, Claude Code·Codex 같은 AI 도구로 리서치와 코드 검증 속도를 높이고 있습니다.

> I research and validate factor strategies in the Korean equity market. I care first about whether a result is reproducible: point-in-time data, realistic costs and liquidity limits, separate IS/OOS runs, and an honest record of what did not work. I automate data and backtest workflows in Python and use AI coding tools (Claude Code, Codex) to speed up research and code review.

## Education & Activities

- **Sogang University** — B.A. Business Administration, Computer Science & Engineering (2023.03 – )
  서강대학교 경영학 · 컴퓨터공학
- **QUANTIFI** — 서강대학교 퀀트금융학회, 부학회장 (Vice President)
  - System Trading 프로젝트 팀장: 전략 공통 데이터 수집 파이프라인 구축 (Python, Airflow)
- **Quantitative Finance Intermediate Level Certificate**

---

## Quant Research · 퀀트 리서치

| Project | Summary | Key result |
|---|---|---|
| [fragility-arss-longshort](https://github.com/helena3773/fragility-arss-longshort) | 거래 집중도로 가중한 하방 위험(Fragility)과 상승·하락 비대칭(A-RSS)을 결합한 업종·베타 매칭 롱숏 전략 — QUANTIFI 2026-2 4팀 | CAGR 22.6% · Sharpe 1.77 · MDD −9.9% · Carhart α 16.8% (t = 6.8) |
| [korea-ivol-anomaly](https://github.com/helena3773/korea-ivol-anomaly) | 60개월 롤링 Carhart 회귀로 고유변동성(IVOL)을 추정하는 4단계 파이프라인 (팩터 → 포트폴리오 → 성과 → 강건성) | CAGR 15.3% · Sharpe 0.92 · α 0.44%/월 (t = 3.6) |
| [korea-high-dividend-top20](https://github.com/helena3773/korea-high-dividend-top20) | DPS 15개월 시차로 미래정보편향을 제거한 고배당 상위 20종목 전략, CAPM·FF3 요인 분석 | CAGR 14.4% vs KOSPI 8.0% · FF3 α 0.56%/월 (t = 2.5) |

## Software & Data · 개발

| Project | Summary | Stack |
|---|---|---|
| [WorldQuant-SummerBootCamp](https://github.com/helena3773/WorldQuant-SummerBootCamp) | WorldQuant BRAIN 리서치 도구 (팀 저장소 fork) — Alpha 시뮬레이션 자동화, 데이터필드 성과를 PostgreSQL에 쌓는 연구 파이프라인, AI 에이전트용 문서 하네스 | Python, PostgreSQL, Streamlit |
| [Bizup_back](https://github.com/helena3773/Bizup_back) · [Bizup_front](https://github.com/helena3773/Bizup_front) | 가게 운영 관리 시스템 — 재고·발주·직원·메뉴 관리 REST API와 웹 프론트엔드 | FastAPI, SQLAlchemy, React, TypeScript |
| [Healthy Real](https://github.com/helena3773/back) | 개인 맞춤형 헬스케어 서비스 팀 프로젝트 ([front](https://github.com/helena3773/front) · [back](https://github.com/helena3773/back) · [back-python](https://github.com/helena3773/back-python)) | Vue, Java, Python |
| [FastAPI-TODO](https://github.com/helena3773/FastAPI-TODO) | FastAPI 기반 TODO 웹 애플리케이션 | FastAPI, HTML |

---

## Research Interests

- **Cross-sectional factor investing** — 저위험·고유변동성 이상현상, 배당·가치 팩터
- **Attention & investor behavior** — 거래량·관심 쏠림이 가격에 미치는 영향
- **Market-neutral long/short construction** — 업종·베타 매칭, 유동성 제약 하의 포트폴리오 구성
- **Robust backtesting** — 미래정보편향 통제, 거래비용·대차비용 민감도, IS/OOS 검증
- **AI-assisted research workflow** — 데이터 파이프라인 자동화, AI 도구를 활용한 리서치·코드 검증

## Tech Stack

**Languages**
- Primary: Python
- Others: SQL, TypeScript, Java

**Core Libraries**
pandas, NumPy, statsmodels, matplotlib, plotly, joblib, FastAPI, SQLAlchemy

**Database**
PostgreSQL, SQL

**Tools**
Jupyter, Git, Airflow, Claude Code, Codex

**Data**
FnGuide DataGuide

---

> 일부 프로젝트는 데이터 라이선스와 파일 용량 때문에 원천 데이터를 포함하지 않았습니다. 대신 README, 코드, 주요 결과로 분석 과정을 확인할 수 있도록 정리했습니다.
> Some repositories do not include raw data because of licensing and file size limits. Each one is organized around its README, code and key results so the workflow can still be reviewed.

## Contact

📧 Email: [jungin307@gmail.com](mailto:jungin307@gmail.com)<br>
GitHub: [github.com/helena3773](https://github.com/helena3773)
