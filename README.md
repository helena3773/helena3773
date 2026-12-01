# Jungin Seo · 서정인

**Quantitative Equity Research · Factor Investing · Automation & Dashboards · AI-assisted Research**<br>
Sogang University — Business Administration · Computer Science & Engineering · QUANTIFI Vice President

📊 **[HS Report Daily](https://helena3773.github.io/hs-report/)** — 매 평일 장 마감 후 자동 발행하는 일간 시장 리포트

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

## 📊 HS Report Daily · 일간 시장 리포트

<a href="https://helena3773.github.io/hs-report/"><img src="assets/hs-report-preview.png" alt="HS Report Daily 표지와 오늘의 요약 페이지 예시" width="100%"></a>

<p align="center">
<a href="https://helena3773.github.io/hs-report/"><b>📖 리포트 보러 가기 →</b></a> &nbsp;·&nbsp;
<a href="https://github.com/helena3773/hs-report">저장소</a> &nbsp;·&nbsp;
<a href="https://helena3773.github.io/hs-report/reports/2026/12/2026-12-01_HS_Daily.html">예시: 2026-12-01호</a>
</p>

`🌐 Live` &nbsp;`🕓 평일 16:16 KST 발행` &nbsp;`📄 HTML · PPTX`

국내외 경제 일정, 뉴스, 시장 지표, DART 공시를 장 마감 직후 한 편의 리포트로 정리합니다.
Claude가 예약 작업으로 매일 자료를 조사해 데이터를 만들고, 직접 만든 Python 생성기가 이를 A4 리포트로 렌더링해 GitHub Pages에 게시합니다. **출처가 확인된 수치만 싣고, 모든 기사와 공시에 원문 링크를 붙이는 것**을 원칙으로 합니다.

> A daily market report published automatically after the Korean market close. Claude researches the day's news, indicators, DART filings and economic calendar on a schedule; a Python generator renders the data into an A4 report (HTML and PPTX) and publishes it to GitHub Pages. Every figure is tied to a source, and every article and filing links to its original.

<table>
<tr>
<td width="50%" valign="top">

### 📰 매일 담기는 내용

| | 페이지 | 구성 |
|---|---|---|
| 1 | 표지 | 한 줄 요약 · 3대 메시지 · 자산별 등락 |
| 2 | 오늘의 요약 | 핵심 지표 6개 · 키워드 표 |
| 3 | 해외 시장 | 美 지수 · 금리·환율·원자재 |
| 4 | 국내 시장·수급 | 지수 마감 · 투자자별 순매수 |
| 5 | 주요 뉴스 | 뉴스 4~7건과 시장 함의 |
| 6 | DART 공시 | 주요 공시와 해석 |
| 7 | 일정·전망 | 경제 일정 · Bottom Line |
| 8 | 출처 | 기사·공시 원문 링크 전체 |

</td>
<td width="50%" valign="top">

### ⚙️ 만드는 방식

- **조사** — 웹 검색으로 전날 미국장, 국내 마감·수급, 원/달러, 뉴스, DART 공시 목록, 향후 일정을 수집
- **데이터** — 하루치 결과를 `data/날짜.json` 한 파일에 출처 링크와 함께 저장
- **검사** — 항목 수·글자 수·링크 형식을 코드로 확인해 레이아웃 넘침과 누락을 차단
- **렌더링** — 같은 데이터로 HTML(인라인 SVG 차트)과 PPTX를 동일한 디자인으로 생성
- **확인·발행** — headless Chrome으로 페이지를 열어 넘침을 점검한 뒤 Pages에 push

`Python` `python-pptx` `SVG` `Playwright` `GitHub Pages` `Claude`

</td>
</tr>
</table>

```mermaid
flowchart LR
    A["평일 16:16<br/>예약 실행"] --> B["웹 조사<br/>뉴스 · 지표 · DART · 일정"]
    B --> C["data/날짜.json<br/>수치 + 출처 링크"]
    C --> D["데이터 검사<br/>항목 수 · 글자 수 · 링크"]
    D --> E["HTML · PPTX 생성<br/>A4 · 남색 · Pretendard"]
    E --> F["렌더링 점검<br/>headless Chrome"]
    F --> G["GitHub Pages 게시"]
```

**작성 원칙**
- **정보 마감 시각을 명시**하고, 그 이후에 나온 기사·공시·지표는 넣지 않습니다.
- 확인하지 못한 수치는 만들지 않고 비우거나 "원문 확인 필요"로 표시합니다. 출처끼리 값이 다르면 1차 출처를 우선합니다.
- 시세·수급처럼 숫자가 정해진 부분은 코드로 표를 만들고, 해석은 "발생 사실 · 시장 영향 · 시사점"을 구분해 적습니다.

---

## Quant Research · 퀀트 리서치

| Project | Summary | Key result |
|---|---|---|
| [fragility-arss-longshort](https://github.com/helena3773/fragility-arss-longshort) | 거래 집중도로 가중한 하방 위험(Fragility)과 상승·하락 비대칭(A-RSS)을 결합한 업종·베타 매칭 롱숏 전략 — QUANTIFI 2026-2 4팀 | CAGR 22.6% · Sharpe 1.77 · MDD −9.9% · Carhart α 16.8% (t = 6.8) |
| [korea-ivol-anomaly](https://github.com/helena3773/korea-ivol-anomaly) | 60개월 롤링 Carhart 회귀로 고유변동성(IVOL)을 추정하는 4단계 파이프라인 (팩터 → 포트폴리오 → 성과 → 강건성) | CAGR 15.3% · Sharpe 0.92 · α 0.44%/월 (t = 3.6) |
| [korea-high-dividend-top20](https://github.com/helena3773/korea-high-dividend-top20) | DPS 15개월 시차로 미래정보편향을 제거한 고배당 상위 20종목 전략, CAPM·FF3 요인 분석 | CAGR 14.4% vs KOSPI 8.0% · FF3 α 0.56%/월 (t = 2.5) |

## System Trading · 시스템 트레이딩 인프라

QUANTIFI System Trading 프로젝트에서 **실시간 매매 엔진**과 **시장 데이터 파이프라인** 두 축으로 진행한 팀 프로젝트입니다. 실계좌 키와 운영 정보가 포함되어 있어 저장소는 비공개로 관리합니다.

<table>
<tr>
<td width="50%" valign="top">

### ⚡ Ignacio &nbsp;`🔒 Private`
**KOSPI200·KOSDAQ150 선물 실시간 자동매매 프레임워크**

시세 수신 → 전략 실행 → 주문 → 체결 처리까지 이벤트 기반으로 연결한 트레이딩 엔진

`Python` `asyncio` `WebSocket` `REST API` `PostgreSQL` `pytest`

📅 2025.05 – 2026.02 · 106 commits · Python 약 14,500줄

</td>
<td width="50%" valign="top">

### 🗄️ alba &nbsp;`🔒 Private`
**한국 시장 데이터 수집·정제 파이프라인과 모니터링 대시보드**

KRX·KIS에서 매일 수집 → 백테스트용 변환 → 품질 점검 → 대시보드까지 자동화한 데이터 인프라

`Airflow` `Docker` `polars` `Parquet` `Streamlit` `SQL`

📅 2023.07 – 2026.04 · 82 commits · Python 약 9,400줄

</td>
</tr>
</table>

<details open>
<summary><b>⚡ Ignacio — 실시간 자동매매 프레임워크 자세히 보기</b></summary>

<br>

**아키텍처** — 시장 데이터와 내 주문의 체결 응답(ExecutionReport)을 서로 다른 경로로 분리해, 실전에서 가장 사고가 잦은 "시장 체결 vs 내 주문 체결" 혼동을 코드 구조로 차단했습니다.

```mermaid
flowchart TB
    A["KIS 실시간 시세<br/>WebSocket"] -->|"Quote · Tick"| B["MarketDataHub"]
    B -->|publish| C["StrategyExecutor<br/>단일 asyncio 루프 · 전략별 순차 큐"]
    C --> D["Strategy<br/>on_quote · on_filled · on_ack"]
    D -->|"place · cancel"| E["OrderService → OrderManager"]
    E --> F["KIS Driver"]
    E --> G["외부 DMA Driver"]
    G -.->|"체결 응답 (ACK)"| H["ExecutionReportRouter<br/>중복·역순 이벤트 폐기"]
    H -->|"해당 전략에만 전달"| C
```

| 구성 요소 | 역할 | 설계 포인트 |
|---|---|---|
| **MarketDataHub** | 시세(호가·체결)를 전략에 broadcast | 시장 데이터만 처리, 주문 응답 유입 차단 |
| **StrategyExecutor** | 모든 전략 콜백을 실행하는 단일 지점 | 전략별 전용 큐 + 단일 consumer로 **이벤트 순서 보장**, 경쟁 상태·중복 실행 원천 차단. 체결 응답은 절대 drop하지 않고, 시세는 과부하 시 최신값만 유지(backpressure) |
| **ExecutionReportRouter** | 내 주문의 접수·체결·취소·거절을 해당 전략에만 전달 | `client_order_id` → 전략 역참조, 중복 이벤트·역순 시퀀스 자동 폐기 |
| **OrderService · OrderManager** | 전략과 증권사 API 분리 | 증권사별 Driver를 꽂아 쓰는 구조, `config.yaml`로 종목·전략별 주문 경로 라우팅 |
| **Order Book** | 전략별 주문·체결 장부 | 체결 응답 기준으로 포지션 정합성 유지, 모의 실행(run-test) 모드 지원 |

**구현된 전략**

| 전략 | 로직 |
|---|---|
| Volatility Breakout (Long / Short) | 전일 고저 범위 × 임계값을 기준가에 더해 돌파 시 진입, 손절·시간 청산 |
| Channel Breakout Split | 장 초반 형성된 고가 채널 상향 돌파 시 분할 매수, 손절 |
| EOD Split (Long / Short) | 선물 수익률 임계값 기반 진입, 예약 시각·손절 청산 |
| Dynamic Multi-unit | KP200·KQ150 선물에 여러 전략 유닛을 묶어 운용, 진입 횟수(bullet) 관리 |

**데이터 수집 모듈** — 국내 선물·옵션 전광판, 분봉, 투자자별 매매동향(일별·시간대별), 해외 선물 COT·분봉, 해외 옵션 틱

**검증** — 이벤트 순서 보장, backpressure 정책, 비동기 콜백 실행, 시세·주문 연동 통합 테스트를 `pytest`로 자동화

</details>

<details open>
<summary><b>🗄️ alba — 데이터 수집 파이프라인 자세히 보기</b></summary>

<br>

**파이프라인** — Docker 위의 Airflow가 매 거래일 밤 DAG를 순서대로 실행해, 다음 날 아침이면 백테스트에 바로 쓸 수 있는 데이터가 쌓이도록 자동화했습니다.

```mermaid
flowchart TB
    subgraph NIGHT["매 거래일 밤 (Airflow on Docker)"]
        direction LR
        A["22:00<br/>지수 구성종목"] --> B["23:00<br/>KRX 일일 배치"] --> C["23:30<br/>KIS 1분봉"] --> D["23:45<br/>변환·리샘플<br/>연결선물"] --> E["00:30<br/>품질 점검"]
    end
    G["장중 매분<br/>투자자별 매매동향"] --> P[("Parquet 데이터 레이크")]
    E --> P
    P --> F["Streamlit 모니터링 대시보드"]
    P --> H["alba Python API<br/>백테스트·리서치"]
```

| DAG | 스케줄 | 내용 |
|---|---|---|
| `krx_index_constituents` | 평일 22:00 | 163개 지수 구성종목 수집 (2004년~) |
| `krx_daily_batch` | 평일 23:00 | 지수시세·전종목 시세/등락률·업종·ETF·외국인 보유·파생상품 시세·투자자별 거래대금 등 10개 항목 (1980년~) |
| `kis_minute_batch` | 평일 23:30 | 주식·ETF·ELW·ETN·선물·옵션 전 종목 1분봉 (약 7,200종목) |
| `convert_raw_to_bt` | 평일 23:45 | 원천 → 백테스트 포맷 변환, 수정비율 반영, 상위 주기 리샘플, 연결선물 생성 |
| `data_quality_check` | 화–토 00:30 | 수집 파일 존재·정합성 점검 후 결과를 Parquet 로그로 저장 |
| `kis_investor_trading_time` | 장중 매분 | KOSPI·KOSDAQ 투자자 12개 유형별 매수·매도·순매수 스냅샷 |

**운영 안정성 설계**
- **거래일 판별**: 비거래일이면 전체 스킵, 1980–2005 휴장일 캘린더 내장
- **차단 방지**: 크롤링 항목을 순차 실행하고 요청 간 대기, 개별 항목이 실패해도 다음 항목은 계속 실행
- **실패 구분**: "데이터 없음"과 "수집 실패"를 분리해 조용히 누락되는 데이터를 탐지
- **알림·복구**: 장애 알림 인터페이스(텔레그램 연동 단계적 도입), 머신 재가동 시 누락일 자동 backfill 설계
- **검증**: 기존 서버 데이터와 bar 단위로 대조 — 선물 **100% 일치**, 옵션 사실상 동일, 주식 OHLC 97% 일치

**📊 모니터링 대시보드 (Streamlit)** — 데이터 소스별 최신 수집일(신선도), 최근 7일 정합성 체크와 실패 항목, 디스크 사용량을 한 화면에서 확인

**연구용 확장** — KIS WebSocket으로 종목별 **10단계 호가 × 1분** 고빈도 데이터셋을 수집하는 모듈과, 과거 데이터와 같은 스키마로 이어 붙이는 연속성 검증 도구

**분석용 API** — `pip install`로 설치해 한 줄로 데이터를 불러오는 Python 인터페이스

```python
from alba import Alba
api = Alba()
api.high_level.futures.get_minute_future_data("KP200F", date_from="2020-01-01")
```

</details>

---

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
