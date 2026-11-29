# Jungin Seo · 서정인

**Quantitative Equity Research · Factor Investing · Automation & Dashboards · AI-assisted Research**<br>
Sogang University — Business Administration · Computer Science & Engineering · QUANTIFI Vice President

---

## About

한국 주식시장에서 팩터 전략을 설계하고 검증하는 퀀트 리서치를 하고 있습니다.
수익률보다 **그 성과가 실제로 재현 가능한가**를 먼저 따집니다. 미래정보 없는 데이터, 현실적인 거래비용과 유동성 제약, IS/OOS 분리, 그리고 잘 안 된 결과까지 기록하는 것을 원칙으로 합니다.
데이터 수집부터 백테스트까지의 반복 작업은 Python 파이프라인으로 자동화합니다. 서비스 개발에서는 Jenkins·Docker로 빌드·배포를 자동화하고 Prometheus·Loki·Grafana 대시보드로 운영 상태를 모니터링했습니다. Claude Code·Codex 같은 AI 도구로 리서치와 코드 검증 속도를 높이고 있습니다.

> I research and validate factor strategies in the Korean equity market. I care first about whether a result is reproducible: point-in-time data, realistic costs and liquidity limits, separate IS/OOS runs, and an honest record of what did not work. I automate data and backtest workflows in Python, have built CI/CD pipelines (Jenkins, Docker, k3s) and monitoring dashboards (Prometheus, Loki, Grafana) for web services, and use AI coding tools (Claude Code, Codex) to speed up research and code review.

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

## Automation · Monitoring · Dashboard · 자동화와 대시보드

### [FastAPI-TODO](https://github.com/helena3773/FastAPI-TODO) — 배포 자동화부터 모니터링 대시보드까지

작은 웹 앱 하나에 **빌드·테스트·코드 품질·모니터링·부하 테스트·로그 수집**을 릴리즈마다 한 단계씩 쌓아 올린 DevOps 프로젝트입니다. 전체를 `docker-compose` 한 번으로 띄울 수 있게 구성했습니다.

| Release | 추가한 것 | Tools |
|---|---|---|
| [v3.0.0](https://github.com/helena3773/FastAPI-TODO/releases/tag/v3.0.0) | 빌드·배포 자동화 | Docker, Jenkins |
| [v4.0.0](https://github.com/helena3773/FastAPI-TODO/releases/tag/v4.0.0) | 자동 테스트로 안정적 배포 | Pytest |
| [v5.0.0](https://github.com/helena3773/FastAPI-TODO/releases/tag/v5.0.0) | 정적 코드 분석 | SonarQube |
| [v6.0.0](https://github.com/helena3773/FastAPI-TODO/releases/tag/v6.0.0) | 앱·호스트·컨테이너 메트릭 수집과 **모니터링 대시보드** | Prometheus, Grafana, Node Exporter, cAdvisor |
| [v7.0.0](https://github.com/helena3773/FastAPI-TODO/releases/tag/v7.0.0) | 성능·부하 테스트와 결과 시계열 저장 | JMeter, InfluxDB, Grafana |
| [v8.0.0](https://github.com/helena3773/FastAPI-TODO/releases/tag/v8.0.0) | 로그 수집·시각화, Python 부하 생성기 | Loki, Grafana |

### 그 밖의 프로젝트

| Project | 자동화·대시보드 관점에서 한 일 | Stack |
|---|---|---|
| [Healthy Real](https://github.com/helena3773/back-python-tmp) · 팀 프로젝트 | 개인 맞춤형 헬스케어 서비스의 추천 서비스를 **Jenkins 파이프라인**(Checkout → Docker 빌드·푸시 → SonarQube → Quality Gate → main 병합 → **k3s 배포**)으로 자동화. Prometheus **커스텀 exporter**(요청 수·지연시간·CPU·메모리)와 Promtail → Loki 로그 수집을 붙이고, front·back·back-python 전체에 SonarQube 분석 적용. DB API와 JUnit 테스트 작성 ([front](https://github.com/helena3773/front) · [back](https://github.com/helena3773/back) · [back-python](https://github.com/helena3773/back-python)) | Jenkins, Docker, k3s, Prometheus, Loki, SonarQube |
| [Bizup](https://github.com/helena3773/Bizup_back) ([front](https://github.com/helena3773/Bizup_front)) | 가게 운영 **관리 대시보드** — 메뉴·재고·발주 추천·품절 관리 탭. **가상 매출 시뮬레이터**가 주기적으로 매출을 만들고 재고를 실시간 자동 차감, 재고 수준으로 발주량을 추천. CSV 업로드로 메뉴 일괄 등록, 재고 부족·품절·발주 알림 설정 | FastAPI, SQLAlchemy, SQLite, React, TypeScript |
| [WorldQuant-SummerBootCamp](https://github.com/helena3773/WorldQuant-SummerBootCamp) · 팀 저장소 fork | WorldQuant BRAIN 리서치 도구 — Alpha 시뮬레이션 자동화, 데이터필드 성과를 PostgreSQL에 쌓는 연구 파이프라인과 Streamlit 대시보드, AI 에이전트용 문서 하네스 | Python, PostgreSQL, Streamlit |

---

## Research Interests

- **Cross-sectional factor investing** — 저위험·고유변동성 이상현상, 배당·가치 팩터
- **Attention & investor behavior** — 거래량·관심 쏠림이 가격에 미치는 영향
- **Market-neutral long/short construction** — 업종·베타 매칭, 유동성 제약 하의 포트폴리오 구성
- **Robust backtesting** — 미래정보편향 통제, 거래비용·대차비용 민감도, IS/OOS 검증
- **AI-assisted research workflow** — 데이터 파이프라인 자동화, AI 도구를 활용한 리서치·코드 검증
- **Automation & observability** — CI/CD 파이프라인, 메트릭·로그 기반 모니터링 대시보드

## Tech Stack

**Languages**
- Primary: Python
- Others: SQL, TypeScript, Java

**Core Libraries**
pandas, NumPy, statsmodels, matplotlib, plotly, joblib, FastAPI, SQLAlchemy

**Database**
PostgreSQL, SQLite, MySQL

**Automation · DevOps**
Docker, Jenkins, k3s, Airflow, Pytest, JMeter, SonarQube

**Monitoring · Dashboard**
Grafana, Prometheus, Loki, InfluxDB, Streamlit

**AI Tools**
Claude Code, Codex

**Tools**
Jupyter, Git

**Data**
FnGuide DataGuide

---

> 일부 프로젝트는 데이터 라이선스와 파일 용량 때문에 원천 데이터를 포함하지 않았습니다. 대신 README, 코드, 주요 결과로 분석 과정을 확인할 수 있도록 정리했습니다.
> Some repositories do not include raw data because of licensing and file size limits. Each one is organized around its README, code and key results so the workflow can still be reviewed.

## Contact

📧 Email: [jungin307@gmail.com](mailto:jungin307@gmail.com)<br>
GitHub: [github.com/helena3773](https://github.com/helena3773)
