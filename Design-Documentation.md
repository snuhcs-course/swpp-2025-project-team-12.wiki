# 1. Document Revision History
| Version | Date | Description |
|---------|------|-------------|
| 1.0 | 2025.09.30 | Initial version |
| 1.1 | 2025.10.04 | Modified system design |
| 1.2 | 2025.10.18 | Complemented system design |
| 1.3 | 2025.11.02 | Added testing plan |
| 1.4 | 2025.11.06 | Updated System Design |

# 2. System Design
## 2.1 System Architecture
### 2.1.1 Overview (2025-11-16 ver)
![system_architecture_diagram](https://github.com/user-attachments/assets/d6e29c11-8645-4472-9243-d66cc923008e)

### 2.1.2 Components & Data Flow

- **Frontend (Android)**
  - Renders Home/Recommendations, Stock Detail, Market Index, History, Profile/Settings
  - Communicates with Backend (Django REST) over **HTTPS** (JWT in HttpOnly cookie)

- **Backend (Django REST Framework)**
  - Reads precomputed datasets from **AWS S3** (articles, price/financial, company profile, market index)
  - Exposes endpoints:
    - `/marketindex/*`, `/articles/*` (current)
    - `/recommendation/*`, `/auth/*`, `/users/*` (planned/ongoing)
  - Invokes **LLM** to generate daily recommendations & reasoning (with news citations)

- **Crawlers / Schedulers (cron)**
  - **06:00 KST daily**: prepare today’s recommendation set (articles digest, sentiment, index summary)
  - **19:00 KST on trading days**: fetch & store latest **price/financial snapshots** to S3 (`price-financial-info`) after market close (KST 15:30)
  - **19:00 KST on the first trading day of each month**: update **company profiles** to S3 (`company-profile`)

- **Storage**
  - **AWS S3** as primary data lake (parquet/JSON); optional RDB for users, preferences, recommendation history
  - Data paths:
    - `s3://.../price-financial-info/year={y}/month={m}/market={market}/{date}.parquet`
    - `s3://.../company-profile/year={y}/month={m}/market={market}/{date}.parquet`

- **Security / Ops**
  - HTTPS enforced; JWT access/refresh with rotation
  - Secrets via **IAM Role** or `.env` sourced by cron (**no secrets in crontab**)
  - Logs: stdout/stderr redirected to rotating logs; PII redaction where applicable

- **End-to-end Flow (Daily)**
  1) (19:00 KST, trading days) price/financial snapshot → S3  
  2) (06:00 KST, daily) backend aggregates articles + index summary + prior snapshots → LLM → recommendation set  
  3) Frontend fetches `/marketindex/*`, `/articles/*`, `/recommendation/*` → renders Home/Detail/Index/History

## 2.2 Data Model & Class Diagram
The diagram below summarizes core domain models and relations.

### 2.2.1 Android

![android_class_diagram](https://github.com/user-attachments/assets/486af545-65e7-4b15-98bc-bd00389683e2)

**Layer 1: Activities (Application Entry Points)**

Main Activity - primary navigation coordinator
Authentication activities (SignIn, SignUp)
Profile setup activities (SetInterest, SetStyle, SetPortfolio)
User management activities (FavoriteList, ChangeName, ChangePassword, Withdraw)
Start flow activities (Splash, Start)

**Layer 2: Fragments (UI Layer)**

StockFragment - stock recommendations display
StockDetailFragment - individual stock details with charts
MarketIndexFragment - KOSPI/KOSDAQ indices
StockIndexDetailFragment - historical index analysis
ProfileFragment - user profile and settings

**Layer 3: ViewModels (Presentation Logic)**

StockViewModel, StockDetailViewModel
MarketIndexViewModel, StockIndexDetailViewModel
ProfileViewModel, PortfolioViewModel, FavoriteListViewModel

**Layer 4: Data Layer (Repositories)**

Repository interfaces and implementations
RemoteRepository, RemoteStockRepository
MarketIndexRepository, MockRepository

**Layer 5: Network Layer**

RetrofitInstance - HTTP client configuration
ApiService - REST API endpoints
MyCookieJar - session management

**Layer 6: Database and Cache**

AppDatabase (Room)
Cache entities and DAOs
Type converters
DataStore for preferences

**Layer 7: Data Models**

Authentication DTOs
Stock and Market DTOs
Response wrappers
Domain models

**Layer 8: UI Components and Utilities**

Chart components (MPAndroidChart integration)
RecyclerView adapters
Common utilities and formatters
ServiceLocator for dependency injection

### 2.2.2 Backend

#### 2.2.2.1 Backend Class Diagram

![backend_class_diagram](https://github.com/user-attachments/assets/a3087caf-d357-438f-ab27-9a35805ba68b)

This diagram shows the Django REST Framework backend architecture organized into layers:

**Models Layer (Data/Database):**

User - authentication and profile management
Style - user preferences and investment strategy
RecommendationBatch - container for daily stock recommendations
RecommendationItem - individual stock recommendations
Enums (TextChoices) for batch levels, audience, regime, and direction

**Views Layer (API Endpoints):**

APIView - core operations (health, data reload, stock overview/reports, company list)
Recommendations API - today's and historical recommendations
User API - authentication (CSRF, login, signup, preferences, portfolio)
MarketIndex API - KOSPI/KOSDAQ data and LLM summaries
Articles API - top news articles

**Services Layer:**

S3 Services (S3BaseClient, FinanceBucket) - AWS S3 data retrieval
ArticleService - news article management
MarketIndexManager - stock index operations
LLM Services - AI-generated summaries
InstantDataService - cache management

**Utilities Layer:**

Decorators (@default_error_handler, @require_auth)
Utility functions (pagination, validation, API helpers)
Authentication utils (JWT token handling, store)
Data processing (type conversion, logging, timestamps)

**Crawlers Layer:**

Finance Crawler - stock prices and financial data
Market Index Crawler - KOSPI/KOSDAQ data
Articles Crawler - news scraping
Price-Financial Crawler - historical data

#### 2.2.2.2 Database Model Diagram (ERD)
![database_model_diagram (1)](https://github.com/user-attachments/assets/4a69163e-64b7-4407-a928-cbd597c37874)
This diagram shows the MySQL database schema with 4 main tables:

**user_user:**

id (PK), password, name (unique), portfolio (JSON), refresh_token
Main authentication table with JWT support

**user_style:**

id (PK), user_id (FK), interests (JSON), strategy (JSON), create_at
One-to-many relationship with User
Stores user preferences and investment approach

**recommendation_batches:**

Batch container with market_date, risk_profile, level, audience, regime
Metadata: source, model_id, inputs_hash, prompt_version
notes (JSON) for market overview
Unique constraint on (date, profile, level, industry, audience)

**recommendation_items:**

Individual recommendations with batch_id (FK), rank, ticker, name
news (JSON array), reason (JSON), expected_direction
conviction (0.0-1.0), score, score_breakdown (JSON)
Cascade delete when batch is removed
Unique constraints on (batch, rank) and (batch, ticker)

# 2.3 Implementation Details

This section describes the backend implementation details, including key API endpoints, data formats, and crawling schedules.

### 2.3.1 Market Index

**Purpose:** Provide KOSPI/KOSDAQ index data for current status, historical view, and summary statistics.  
Data is stored in **Amazon S3** each day and served to frontend via REST API.

- **Data Storage Path (S3 Partitioning):**
  ```
  s3://swpp-12-bucket/market-index/year={YYYY}/month={MM}/date={YYYY-MM-DD}/index={KOSPI|KOSDAQ}.json
  ```
  Example:  
  `s3://swpp-12-bucket/market-index/year=2025/month=10/date=2025-10-02/index=KOSPI.json`

- **Schedule:**  
  - **06:00 KST (Daily):** The system summarizes and publishes the latest values for API use.

- **Endpoints:**

  - **`/marketindex/stockindex/latest`**  
    **Method:** GET  
    **Description:** Fetches the most recent KOSPI/KOSDAQ index data from S3.

    **Response:**
    ```json
    {
      "status": "success",
      "data": {
        "KOSPI": {
          "change_amount": 93.38,
          "change_percent": 2.7,
          "close": 3549.21,
          "date": "2025-10-02",
          "high": 3565.96,
          "low": 3512.16,
          "open": 3525.48,
          "volume": 402100
        },
        "KOSDAQ": {
          "change_amount": 8.91,
          "change_percent": 1.05,
          "close": 854.25,
          "date": "2025-10-02",
          "high": 854.87,
          "low": 848.75,
          "open": 853.4,
          "volume": 800
        }
      }
    }
    ```

  - **`/marketindex/history/{index_type}/?days={days}`**  
    **Method:** GET  
    **Description:** Fetches historical data for either KOSPI or KOSDAQ from S3 for the last *n* days.

    **Response:**
    ```json
    {
      "status": "success",
      "index": "KOSPI",
      "days": 2,
      "count": 2,
      "data": [
        {
          "date": "2025-10-01",
          "close": 3455.83,
          "change_amount": 31.23,
          "change_percent": 0.91
        },
        {
          "date": "2025-10-02",
          "close": 3549.21,
          "change_amount": 93.38,
          "change_percent": 2.7
        }
      ]
    }
    ```

  - **`/marketindex/summary/`**  
    **Method:** GET  
    **Description:** Provides 30-day and 52-week summary statistics calculated from S3 data.

    **Response:**
    ```json
    {
      "status": "success",
      "data": {
        "KOSPI": {
          "latest_close": 3549.21,
          "latest_change_amount": 93.38,
          "latest_change_percent": 2.7,
          "latest_date": "2025-10-02",
          "latest_volume": 402100,
          "30d_high": 3549.21,
          "30d_low": 3142.93,
          "30d_avg": 3329.63,
          "52w_high": 3549.21,
          "52w_low": 2293.7,
          "data_points": 245
        },
        "KOSDAQ": {
          "latest_close": 854.25,
          "latest_change_amount": 8.91,
          "latest_change_percent": 1.05,
          "latest_date": "2025-10-02",
          "latest_volume": 800,
          "30d_high": 874.36,
          "30d_low": 782.51,
          "30d_avg": 829.46,
          "52w_high": 874.36,
          "52w_low": 627.01,
          "data_points": 245
        }
      }
    }
    ```

### 2.3.2 Article Crawler

**Purpose:** Collect and store daily financial news articles for use in LLM-based recommendation reasoning.  
Articles are fetched from Google News RSS feeds, resolved to their original domains, and saved to **Amazon S3** in partitioned format.

- **Data Storage Path (S3 Partitioning):**
  ```
  s3://swpp-12-bucket/articles/year={YYYY}/month={MM}/day={DD}/topic=business/business_top50.json
  ```
  Example:  
  `s3://swpp-12-bucket/articles/year=2025/month=10/day=02/topic=business/business_top50.json`

- **Schedule:**  
  - **06:00 KST (Daily):** Fetches up to 50 articles from Google News “Business” feed.  
  - Articles are parsed with Selenium + BeautifulSoup, stripped of unnecessary tags, and stored in JSON format.

- **Endpoint:** `/articles/{YYYYMMDD}/`  
  **Method:** GET  
  **Description:** Returns the list of business articles collected on a given date.

  **Response:**
  ```json
  [
    {
      "title": "올트먼과 손잡은 이재용·최태원···삼성·SK, 오픈AI 초대형 데이터센터 구축 ‘스타게이트’ 참여한다 - 경향신문",
      "url": "https://www.khan.co.kr/article/202510011846001",
      "source": "khan",
      "published_at": "Wed, 01 Oct 2025 09:46:00 GMT",
      "fetched_at": "2025-10-02T06:00:44+09:00",
      "content": "공유하기 카카오톡 페이스북 X URL 복사 이메일 보기 설정 ...",
      "content_length": 3504
    }
  ]
  ```

- **Additional Notes:**  
  - URL normalization removes tracking parameters (`utm_*`, `gclid`, `fbclid`).  
  - Only valid articles with ≥100 characters of content are stored.  

## 2.3.3 Price Financial Crawler

**Purpose:** Fetch daily closing prices and financial ratios for all listed stocks (KOSPI/KOSDAQ).

- **S3 Path:**  
  ```
  s3://{bucket}/price-financial-info/year={year}/month={month}/market={market}/{date}.parquet
  ```

- **Format:** Parquet (Pandas DataFrame)  
- **Schedule:** **19:00 KST on trading days (UTC+9)** — after market close (KST 15:30).  
- **Storage:** Automatically uploaded to S3 bucket `price-financial-info`.  
- **JSON Conversion Example:**
  ```json
  [
    {
      "ticker": "095570",
      "name": "AJ네트웍스",
      "market": "KOSPI",
      "industry": "일반서비스",
      "close": 4310,
      "change": 35,
      "change_rate": 0.82,
      "market_cap": 195039391290,
      "BPS": 9902.0,
      "PER": 8.89,
      "PBR": 0.44,
      "EPS": 485.0,
      "DIV": 6.26,
      "DPS": 270.0,
      "ROE": 0.04898
    }
  ]
  ```

## 2.3.4 Company Profile Crawler

**Purpose:** Update corporate profiles and descriptions monthly.

- **S3 Path:**  
  ```
  s3://{bucket}/company-profile/year={year}/month={month}/market={market}/{date}.parquet
  ```

- **Format:** Parquet (Pandas DataFrame)  
- **Schedule:** **19:00 KST on the first trading day of each month.**  
- **Storage:** Automatically uploaded to S3 bucket `company-profile`.  
- **JSON Conversion Example:**
  ```json
  [
    {
      "ticker": "095570",
      "explanation": "동사는 2000년 OA기기 및 산업용 특수장비의 대여, 판매를 목적으로 설립되어..."
    }
  ]
  ```

## 2.3.5 Summary of Crawling Schedule

| Crawler | Schedule (KST) | Frequency | Target | S3 Path |
|----------|----------------|------------|---------|----------|
| **Article Crawler** | 06:00 | Daily | Financial news articles | `articles/{YYYYMMDD}.json` |
| **Price/Financial Crawler** | 19:00 | Trading days | Price & financial ratios | `price-financial-info/...` |
| **Company Profile Crawler** | 19:00 | First trading day each month | Corporate info | `company-profile/...` |

## 2.3.6 Integration with Recommendation System

1. **Nightly data preparation**
   - `price-financial-info` and `company-profile` updated at 19:00.
   - Crawled data stored in S3.

2. **Morning aggregation (06:00 KST)**
   - `crawler_main.py` and `stockindex_manager.daily_update()` aggregate:
     - Market index summary  
     - Daily news digest  
     - Latest financial data  
   - Output stored in S3 and used by **LLM Recommendation Generator**.

3. **Frontend request**
   - When user opens app → backend fetches latest results from S3 → returns through `/recommendation/*` or `/marketindex/*` endpoints.

## 2.3.7 Security & Logging

- **Secret Handling:**  
  - No plaintext AWS keys in crontab.  
  - Use IAM Role (preferred) or `.env` loaded via `source` in cron job.  
- **Logging:**  
  - All cron outputs redirected:  
    - `>> /home/ec2-user/crawler.log 2>&1`  
    - `>> /home/ec2-user/marketindex.log 2>&1`  
  - Logs rotated weekly; sensitive data redacted.

## 2.3.8 Data Storage & S3 Configuration

### A: Company Profile
**S3 Path**  
`s3://swpp-12-bucket/company-profile/year={YYYY}/month={MM}/market={kospi|kosdaq}/{date}.parquet`

**Description**  
KOSPI, KOSDAQ의 기업 개요 정보

**Schedule**  
매월 첫 거래일 장 종류 후 오후 8시 30분 이전 보장

**Example (DataFrame)**
| index(ticker) | explanation |
|-------|-------------|
| **005930** | 동사는 1969년 설립된 글로벌 전자 기업이며, DX 부문 9개, DS 부문 5개 ... |
| **005380** | 동사는 1967년 설립됐으며, 자동차 및 부품 제조·판매, 금융, 철도차량 제작을 ... |

### B: Stock Indices
**S3 Path**  
`s3://swpp-12-bucket/stock-indices/year={YYYY}/month={MM}/day={DD}/{KOSPI|KOSDAQ}.json`

**Description**  
KOSPI / KOSDAQ 지수 일별 요약 데이터

**Schedule**  
매 거래일 장 종류 후 오후 8시 이전 보장

**Example (json)**
```json
{
  "index"          : "KOSPI",
  "date"           : "2025-11-04",
  "open"           : 4219.24,
  "high"           : 4226.75,
  "low"            : 4117.91,
  "close"          : 4121.74,
  "change_amount"  : -100.13,
  "change_percent" : -2.37,
  "volume"         : 423500
}
```

### C: Price & Financial Info
**S3 Path**  
`s3://swpp-12-bucket/price-financial-info/year={YYYY}/month={MM}/market={kospi|kosdaq}/{date}.parquet`

**Description**  
KOSPI KOSDAQ 상장사의 주가 및 재무 스냅샷

**Schedule**  
매 거래일 장 종료 후 오후 8시 이전 보장

**Example (DataFrame)**
| index(ticker) | name | market | industry | close | change | change_rate | market_cap | BPS | PER | PBR | EPS | DIV | DPS | ROE |
|---------|------|---------|-----------|--------|---------|--------------|-------------|------|------|------|------|------|------|------|
| **005930** | 삼성전자 | KOSPI | 전기·전자 | 111100 | 3600 | 3.35 | 657671773134200 | 57951.0 | 22.44 | 1.92 | 4950.0 | 1.3 | 1446.0 | 0.0854 |
| **005380** | 현대차 | KOSPI | 운송장비·부품 | 291500 | 1500 | 0.52 | 59686888789000 | 413568.0 | 6.12 | 0.7 | 47615.0 | 4.12 | 12000.0 | 0.1151 |

### D: Price & Financial Info Instant
**S3 Path**  
`s3://swpp-12-bucket/price-financial-info-instant/instant_since_2020.parquet`

**Description**  
빠른 데이터 접근을 위해 2020년부터의 price-financial-info 데이터를 멀티인덱스 형태로 한 파일에 저장

**Schedule**
매 거래일 장 종류 후 오후 8시 30분 이전 보장

**Example (MultiIndex DataFrame)**
| index1(date) | index2(count) | name     | market | industry     |  close | change | change_rate |    market_cap     |    BPS  |  PER  | PBR |   EPS  | DIV |   DPS  |       ROE        | ticker | date |
|:--------------|--------------:|:----------|:--------|:--------------|-------:|-------:|------------:|------------------:|--------:|------:|----:|-------:|----:|-------:|------------------:|:------:|:------:|
| 2025-10-31 | 381 | 삼성전자 | KOSPI | 전기·전자 | 107500 | 3400 | 3.27 | 636361076615000 | 57951.0 | 21.72 | 1.86 | 4950.0 | 1.35 | 1446.0 | 0.0854 | 005930 | 2025-10-31 |
| 2025-10-31 | 783 | 현대차 | KOSPI | 운송장비·부품 | 290000 | 25000 | 9.43 | 59379752140000 | 413568.0 | 6.09 | 0.70 | 47615.0 | 4.14 | 12000.0 | 0.1151 | 005380 | 2025-10-31 |
| 2025-11-03 | 381 | 삼성전자 | KOSPI | 전기·전자 | 111100 | 3600 | 3.35 | 657671773134200 | 57951.0 | 22.44 | 1.92 | 4950.0 | 1.30 | 1446.0 | 0.0854 | 005930 | 2025-11-03 |
| 2025-11-03 | 783 | 현대차 | KOSPI | 운송장비·부품 | 291500 | 1500 | 0.52 | 59686888789000 | 413568.0 | 6.12 | 0.70 | 47615.0 | 4.12 | 12000.0 | 0.1151 | 005380 | 2025-11-03 |

### E: News Articles
**S3 Path:**  
`s3://swpp-12-bucket/news-articles/year={YYYY}/month={MM}/day={DD}/multi_section_top100.json`

**Description:**  
Google News에서 수집한 다중 섹션 상위 100개 뉴스 기사

**Schedule**  
매 첫 거래일 아침 장 시작 전 오전 6시 이전 보장

**Example (json)**
```json
[
  {"title"          : "李, 재계 총수들과 10일 간담회 추진 - 조선일보",
   "url"            : "https://www.chosun.com/politics/politics_general/2025/11/07/K2NYTHYBOFEJBFDI6VDCFFECQQ/",
   "source"         : "chosun",
   "section"        : "BUSINESS",
   "published_at"   : "Thu, 06 Nov 2025 15:47:00 GMT",
   "fetched_at"     : "2025-11-07T06:01:28.585923+09:00",
   "content"        : "마스가 등 대미 투자 후속 논의 이재명 대통령이 오는 10일 이재용 삼성전자 회장, 최태원 ...",
   "content_length" : 1423},
]
```

### F: LLM Output | Market & Index Overview
**S3 Path:**  
`s3://swpp-12-bucket/llm-output/market-index-overview/year={YYYY}/month={MM}/{date}.json`

**Description:**  
시장전반, KOSPI 지수, KOSDAQ 지수에 대한 LLM의 설명

**Schedule**  
매 첫 거래일 아침 장 시작 전 오전 8시 이전 보장

**Example (json)**
```json
{
    "asof_date": "2025-11-06",
    "kospi": {
        "market": "KOSPI",
        "label": "상승",
        "confidence": 0.78,
        "summary": "RSI가 상승권에 머물고 강한 상승 모멘텀이 유지되며 추세 우위가 이어지고 있습니다. 다만 최근 급등 이후 당일 변동폭이 커지고 ..."
    },
    "kosdaq": {
        "market": "KOSDAQ",
        "label": "상승",
        "confidence": 0.72,
        "summary": "RSI가 상승권을 유지하고 모멘텀이 플러스를 유지하며 완만한 상방 흐름이 이어지고 있습니다. 코스피 대비 탄력은 약하지만 추세 훼손 ..."
    },
    "basic_overview": "코스피와 코스닥 모두 RSI가 상승권에 있고 모멘텀이 플러스로 전환되며 위험선호가 회복되는 국면입니다. 다만 양 시장 모두 단기 변동성이 확대 ...",
    "news_overview": "언론에서는 외국인 매도와 대형주 약세로 상승폭이 제한되고 장중 약세 전환 가능성이 언급되는 등 수급 불확실성을 지적하고 있습니다. 동시에 미국 기술주 ..."
}
```

### G: LLM Output | Company Overview
**S3 Path:**  
`s3://swpp-12-bucket/llm-output/company-overview/year={YYYY}/month={MM}/{date}.json`

**Description:**  
KOSPI, KOSDAQ 에 상장된 대체로 모든 종목에 대한 LLM의 설명

**Schedule**  
매 첫 거래일 아침 장 시작 전 오전 8시 이전 보장

**Example (dict | key: ticker(str), value: json)**
```json
{
    "asof_date": "2025-11-06",
    "fundamental_analysis": "현재 PER은 약 20배, PBR은 약 1.7배로 2021 고점 대비 부담은 낮지만 역사 평균 대비로는 중립~약간 높은 ...",
    "technical_analysis": "장기적으로 2025년 7~10월 상승 추세가 뚜렷해지며 고점 갱신 이후 추세 우위를 유지했습니다. 단기적으로 ...",
    "label": "중립",
    "confidence": 0.68,
    "summary": "코스피는 상승 추세를 유지하나 변동성 확대 국면으로 신중한 낙관이 요구됩니다. 삼성전자는 외국인 매도와 ...",
    "news": [
        "코스피, 외국인 매도에 상승폭 제한…삼성전자 10만원선 무너져 - industrynews.co.kr",
        "국민연금, 국내주식 매수 한도 꽉 찼다…증시 '초긴장' - 한국경제",
        "엔비디아가 공급하는 GPU 26만장, AI 데이터센터 5개 규모 - 조선일보",
        "뉴욕증시 'AI거품' 우려 떨치고 반등…나스닥 0.7%↑(종합) - 연합뉴스"
    ]
}
```

# 3. Testing Requirements

## 3.1 Testing Plan

### 3.1.1 Architecture and Testing Goal

**Project Architecture**

#### Backend: Django MVC
- **Model Layer**: Business logic, database operations, data validation
  - Target: 95%+ coverage
  - Focus: S3 integration, API models, authentication logic
  
- **View Layer**: API endpoints, request/response handling
  - Target: 95%+ coverage
  - Focus: All REST endpoints, error handling, authentication

- **Controller/Services**: Business logic, data processing
  - Target: 90%+ coverage
  - Focus: Article services, recommendation logic, market data processing

#### Frontend: Android (Kotlin)
- **Architecture**: TBD (To Be Determined by frontend team)
- **Testing Status**: TODO - Template ready for frontend developers
- **Planned Coverage**: 80%+ (industry standard for mobile)
- **Timeline**: Starting soon (frontend team will implement)

**Overall Coverage Goal: 90%+**
- Rationale: Balance between reliability and development speed
- Critical modules (authentication, S3, API) require 95%+
- Backend-first approach: Achieve backend coverage before frontend implementation

### 3.1.2 Who (Test Responsibility)

**Team Structure (6 members total)**

| Role | Name | Responsibility | Status |
|------|------|---------------|--------|
| **PM** | Mingyun | - Review test coverage reports<br>- Approve PRs based on coverage<br>- Define testing standards | ✅ Active |
| **Backend Developer** | **Jaemin** | - S3, utils, decorators<br>- apps/api, apps/articles<br>- apps/MarketIndex<br>- Maintain 90%+ coverage | ✅ Complete (95%) |
| **Backend Developer** | Donghoon | - apps/user module<br>- User authentication tests<br>- Profile management tests | ✅ Complete (97%) |
| **Frontend Developer** | Hyungseo | - Android UI components<br>- Integration tests | 🔜 Starting Soon |
| **Frontend Developer** | Chanwoo | - Android UI components<br>- Integration tests | 🔜 Starting Soon |
| **Frontend Developer** | Seunghyun | - Android UI components<br>- Integration tests | 🔜 Starting Soon |

**Current Test Coverage by Developer**

*Backend (Jaemin's responsibility):*
- ✅ S3: 99% (178 lines)
- ✅ utils: 100% (90 lines)
- ✅ decorators: 100% (61 lines)
- ✅ apps/api: 93% (217 lines)
- ✅ apps/articles: 95% (285 lines)
- ✅ apps/MarketIndex: 95% (221 lines)

*Backend (Donghoon's responsibility):*
- ✅ apps/user: 97% (593 lines, 19 miss)

*Frontend (All frontend developers):*
- 🔜 Android tests: Starting soon (template and guidelines ready)

### 3.1.3 When (Test Execution Strategy)

**Current Workflow (Iteration 3)**

Our testing workflow follows this sequence:
```
1. Write code
   ↓
2. Write tests for the code
   ↓
3. Run tests locally
   ↓
4. If tests pass → Commit
   ↓
5. Push to feature branch
   ↓
6. Create Pull Request
   ↓
7. PM reviews code + coverage
   ↓
8. If approved → Merge to dev
```

**Test Execution Points**
- **Before Every Commit**: Local test execution (manual)
- **Before PR**: Full test suite with coverage report
- **Before Merge**: PM reviews test results
- **Before Deployment**: Integration tests on dev branch

**Current Status**: Manual execution at each step. CI/CD automation planned for future iterations.

## 3.2 Testing Results (Current Status - Iteration 3)

### 3.2.1 Overall Coverage: **96%** (Backend Only)

**Note**: Frontend testing not yet implemented. Coverage statistics below reflect backend modules only.

### 3.2.2 Backend Coverage by Architecture Layer

#### Model Layer (97%+ ✅)

| Module | Lines | Miss | Coverage | Status |
|--------|-------|------|----------|--------|
| apps/api/models.py | 57 | 0 | 100% | ✅ |
| apps/user/models.py | 14 | 0 | 100% | ✅ |
| S3/__init__.py | 31 | 0 | 100% | ✅ |
| S3/base.py | 99 | 1 | 99% | ✅ |
| S3/finance.py | 48 | 0 | 100% | ✅ |

#### View Layer (97%+ ✅)

| Module | Lines | Miss | Coverage | Status |
|--------|-------|------|----------|--------|
| apps/api/views.py | 58 | 0 | 100% | ✅ |
| apps/articles/views.py | 17 | 0 | 100% | ✅ |
| apps/MarketIndex/views.py | 38 | 1 | 97% | ✅ |
| decorators/require_auth.py | 48 | 0 | 100% | ✅ |
| decorators/default_error_handler.py | 11 | 0 | 100% | ✅ |

#### Controller/Service Layer (96%+ ✅)

| Module | Lines | Miss | Coverage | Status |
|--------|-------|------|----------|--------|
| apps/articles/services.py | 42 | 0 | 100% | ✅ |
| apps/api/recommendations/general.py | 17 | 1 | 94% | ✅ |
| apps/api/recommendations/personalized.py | 29 | 0 | 100% | ✅ |
| apps/api/articles/top.py | 24 | 0 | 100% | ✅ |
| apps/MarketIndex/stockindex_manager.py | 174 | 9 | 95% | ✅ |

#### User Management Layer (97% ✅)

| Module | Lines | Miss | Coverage | Status |
|--------|-------|------|----------|--------|
| apps/user/views.py | 102 | 14 | 86% | ✅ |
| apps/user/tests.py | 96 | 2 | 98% | ✅ |
| apps/user/info/tests.py | 126 | 0 | 100% | ✅ |
| apps/user/style/tests.py | 70 | 0 | 100% | ✅ |
| apps/user/style/page.py | 18 | 2 | 89% | ✅ |
| apps/user/style/root.py | 29 | 1 | 97% | ✅ |
| apps/user/info/name.py | 28 | 0 | 100% | ✅ |
| apps/user/info/password.py | 25 | 0 | 100% | ✅ |
| apps/user/info/profile.py | 28 | 0 | 100% | ✅ |
| apps/user/models.py | 14 | 0 | 100% | ✅ |

#### Utility Layer (100% ✅)

| Module | Lines | Miss | Coverage | Status |
|--------|-------|------|----------|--------|
| utils/debug_print.py | 4 | 0 | 100% | ✅ |
| utils/for_api.py | 20 | 0 | 100% | ✅ |
| utils/pagination.py | 12 | 0 | 100% | ✅ |
| utils/time.py | 3 | 0 | 100% | ✅ |
| utils/token_handler.py | 20 | 0 | 100% | ✅ |
| utils/validation.py | 31 | 0 | 100% | ✅ |

### 3.2.3 Module Summary

| Module | Total Lines | Coverage | Status |
|--------|-------------|----------|--------|
| **S3** | 178 | 99% | ✅ |
| **utils** | 90 | 100% | ✅ |
| **decorators** | 61 | 100% | ✅ |
| **apps/api** | 217 | 98% | ✅ |
| **apps/articles** | 285 | 95% | ✅ |
| **apps/MarketIndex** | 221 | 95% | ✅ |
| **apps/user** | 593 | 97% | ✅ |

### 3.2.4 Test Statistics

- **Total Tests**: 459 tests
- **Passing**: 420 tests (91.5%)
- **Failing**: 39 tests (8.5% - mostly integration tests requiring live S3 data)
- **Test Execution Time**: ~33 seconds
- **Test Files**: 15+ files

**Note on Failing Tests**: Most failures are due to:
1. LLM recommendation pipeline incomplete - S3 data upload temporarily unavailable for recent dates
2. API authentication requirements (personalized endpoints)
3. These are expected failures for integration tests without complete infrastructure

### 3.2.5 Coverage by Test Type

**Unit Tests (Primary Focus)**
- Coverage: 95%+
- Tests: ~380 tests
- Status: ✅ Complete
- Execution: Fast (~15 seconds)

**Integration Tests**
- Coverage: Variable (depends on live data availability)
- Tests: ~79 tests
- Status: ⚠️ Some failures due to missing S3 data
- Execution: Slower (~18 seconds)

### 3.2.6 Excluded from Coverage

**By Design:**
- `apps/articles/crawler_main.py`: 93% (CLI tool, `__main__` block excluded)
- `apps/MarketIndex/stockindex_manager.py`: 95% (CLI `__main__` block excluded)
- `manage.py`: Django boilerplate
- `*/migrations/*`: Auto-generated files
- `*/__pycache__/*`: Compiled bytecode

**Lower Priority:**
- None - All modules meet coverage standards ✅

## 3.3 Test Types and Methodology

### 3.3.1 Unit Tests (Primary)
- **Purpose**: Validate individual functions and methods in isolation
- **Tools**: pytest, unittest.mock
- **Scope**: 
  - Business logic validation
  - Data processing functions
  - Utility functions
  - Model methods
- **Coverage Target**: 95%+
- **Example**:
```python
def test_get_stock_info_kospi(self, mock_post):
    """Test KOSPI data fetching"""
    # Arrange
    mock_response = create_mock_csv_response()
    mock_post.return_value = mock_response
    
    # Act
    result = get_stock_info("20251104", "STK")
    
    # Assert
    assert isinstance(result, pd.DataFrame)
    assert '005930' in result.index
```

### 3.3.2 Integration Tests
- **Purpose**: Validate component interactions and API contracts
- **Tools**: Django TestCase, RequestFactory
- **Scope**:
  - API endpoint responses
  - Database operations
  - S3 data flow
  - Authentication flows
- **Coverage Target**: 90%+
- **Example**:
```python
def test_api_recommendations_general(self):
    """Test general recommendations endpoint"""
    response = self.client.get('/api/recommendations/general/')
    
    self.assertEqual(response.status_code, 200)
    data = response.json()
    self.assertIn('recommendations', data)
```

### 3.3.3 Mock Testing Strategy
- **S3 Operations**: Mock boto3 client to avoid real AWS calls
- **External APIs**: Mock requests library for news/market data
- **Database**: Use Django test database (automatic cleanup)
- **Time-Dependent Code**: Mock datetime for deterministic tests
- **File I/O**: Mock file operations for speed

## 3.4 Test Execution Commands

### 3.4.1 Running Tests Locally
```bash
# Run all tests
python manage.py test

# Run with coverage
coverage run manage.py test
coverage report --omit="*/tests/*,*/migrations/*"

# Run specific module
python manage.py test apps.api.tests

# Run with verbose output
python manage.py test -v 2

# Generate HTML coverage report
coverage html
open htmlcov/index.html
```

### 3.4.2 Running Specific Test Categories
```bash
# Unit tests only
python manage.py test S3.tests utils.tests decorators.tests

# Integration tests only
python manage.py test apps.api.tests.integration

# Single test file
python manage.py test apps.api.tests.integration.test_s3_and_db_integration

# By module
coverage report --include="S3/*" --omit="*/tests/*"
coverage report --include="utils/*" --omit="*/tests/*"
coverage report --include="decorators/*" --omit="*/tests/*"
coverage report --include="apps/api/*" --omit="*/tests/*"
coverage report --include="apps/articles/*" --omit="*/tests/*"
coverage report --include="apps/MarketIndex/*" --omit="*/tests/*"
```

## 3.5 Quality Gates and Standards

### 8.5.1 Pre-Merge Checklist
- [ ] All unit tests pass locally
- [ ] Coverage ≥ 90% for new code
- [ ] No new linting errors
- [ ] Code review approved by PM
- [ ] Integration tests pass (or failures documented)

### 3.5.2 Coverage Standards by Module Type
- **Critical Modules** (S3, Authentication, API): 95%+ required
- **Business Logic** (Services, Models): 90%+ required
- **Views/Controllers**: 90%+ required
- **Utilities**: 95%+ required
- **CLI Tools**: 80%+ acceptable (main blocks excluded)

## 3.6 Known Issues and Future Improvements

### 3.6.1 Current Limitations
1. **Integration Test Failures**: Some tests fail due to incomplete LLM pipeline
   - Reason: LLM recommendation logic still in development, S3 data upload temporarily paused
   - Solution: Complete LLM pipeline implementation or use mock data for tests
   
2. **Manual Test Execution**: No CI/CD automation yet
   - Planned: GitHub Actions in future iterations

3. **Frontend Testing**: Template ready, implementation starting soon
   - Status: Backend testing complete, frontend team ready to start
   - Tools: Android Testing Framework (JUnit, Espresso)
   - Timeline: Starting implementation in current iteration

### 3.6.2 Future Testing Goals (Post-Iteration 3)
- [ ] Achieve 97%+ overall backend coverage
- [ ] **Implement Android frontend tests (In Progress)** - Frontend team starting implementation
- [ ] Add E2E tests (Espresso for Android)
- [ ] Set up CI/CD pipeline (GitHub Actions)
- [ ] Improve integration test data management
- [ ] Add performance regression tests
- [ ] Implement mutation testing for critical paths