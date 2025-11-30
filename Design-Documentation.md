# 1. Document Revision History
| Version | Date | Description |
|---------|------|-------------|
| 1.0 | 2025.09.30 | Initial version |
| 1.1 | 2025.10.04 | Modified system design |
| 1.2 | 2025.10.18 | Complemented system design |
| 1.3 | 2025.11.02 | Added testing plan |
| 1.4 | 2025.11.06 | Updated System Design |
| 1.5 | 2025.11.30 | Updated Backend design diagram |

# 2. System Design
## 2.1 System Architecture
### 2.1.1 Overview (2025-11-25 ver)
<img style="width: 100px; height: auto;" alt="System Architecture Diagram" src="https://github.com/user-attachments/assets/73362e35-cf40-43fa-ac63-cb8d06687fa3" />

### 2.1.2 Components & Data Flow

- **Frontend (Android)**
  - Renders Home/Overview of Analysis, Stock Detail, Market Index, Profile/Settings
  - Communicates with Backend (Django REST) over **HTTPS** (JWT in HttpOnly cookie)
  - Automatic Login supported with cookies in data store

- **Backend (Django REST Framework)**
  - Reads precomputed datasets from **AWS S3** (analyses, company profiles/details including price&financial, articles, market index)
  - Exposes endpoints:
    - `/marketindex/*`
    - `/api/*`
    - `/articles/*`
    - `/users/*`
  - Invokes **LLM** to generate daily analyses (with news citations)

- **Crawlers / Schedulers (cron)**
  - **06:00 KST daily**: prepare today’s recommendation set (articles digest, sentiment, index summary)
  - **19:00 KST on trading days**: fetch & store latest **price/financial snapshots** to S3 (`price-financial-info`) after market close (KST 15:30)
  - **19:00 KST on the first trading day of each month**: update **company profiles** to S3 (`company-profile`)

- **LLM Caller**
  - Use GPT-5 and GPT-5-nano models to generate stock analyses
  - Applying RAG with OpenAI Embeddings

- **User Database**
  - **AWS RDS** with **MySQL** as user information database
  - user information: username, password, tokens, 

- **Data Storage**
  - **AWS S3** as primary data lake (parquet/JSON)
  - Contains financial data, market snapshots, and articles from crawlers
  - Data paths:
    - `s3://.../price-financial-info/year={y}/month={m}/market={market}/{date}.parquet`
    - `s3://.../company-profile/year={y}/month={m}/market={market}/{date}.parquet`

- **Analyses Storage**
  - **AWS S3** having stock analyses from LLM call

- **Security / Ops**
  - HTTPS enforced; JWT access/refresh with rotation
  - Secrets via **IAM Role** or `.env` sourced by cron (**no secrets in crontab**)
  - Logs: stdout/stderr redirected to rotating logs; PII redaction where applicable

- **End-to-end Flow**
  1) (19:00 KST, trading days) **Crawlers** -- price/financial snapshot -→ **Data Storage**
  2) (06:00 KST, daily) **Crawlers** -- articles -→ **Data Storage**
  3) **Data Storage** -- articles + index summary + prior snapshots -→ **LLM Caller**
  4) **LLM Caller** request generation for stock analyses
  5) **LLM Caller** -- generated daily stock analyses -→ **Analyses Storage**
  6) **Django REST API Server** fetches from **Data Storage** and **Analyses Storage**
  7) Android **Client** fetches `/marketindex/*`, `/api/*`, `/articles/*` → renders Home/Detail/Index/History

## 2.2 Data Model & Class Diagram

### 2.2.1 Android

![514875415-486af545-65e7-4b15-98bc-bd00389683e2](https://github.com/user-attachments/assets/7a45613d-b808-451b-9b7f-faea488bdf62)

Layer 1: Model Layer

* Enums: Tag (stock sectors), Style (investment style), PasswordState (validation states)

Layer 2: Data Transfer Objects (DTO)

* RecommendationDto - stock recommendation data
* StockDetailDto - detailed stock information
* StockIndexData - market index data

Layer 3: Database Layer (Room)

* AppDatabase - Room database with DAO accessors
* BriefingDao - data access for briefing cards
* Entities: BriefingCardCache, CachedHistory

Layer 4: Network Layer

* ApiService - REST API interface (getBriefingList, getStockOverview, getStockReport, etc.)
* RetrofitInstance - HTTP client singleton with cookie management
* ProxyCookieJar - session/cookie persistence

Layer 5: Repository Layer

* Repository interface - data operation contracts
* RemoteRepository - coordinates ApiService and DAOs
* MarketIndexRepository - market index data operations

Layer 6: ViewModel Layer

* StockViewModel, StockDetailViewModel - stock-related presentation logic
* MarketIndexViewModel, StockIndexDetailViewModel - index-related presentation logic
* PortfolioViewModel, ProfileViewModel - user portfolio and profile logic
* LoadResult - sealed class for async state (Loading, Success, Empty, Error)
* ViewModelFactories - factory classes for ViewModel instantiation

Layer 7: UI Layer - Fragments

* StockFragment - stock recommendations display
* StockDetailFragment - individual stock details with charts
* MarketIndexFragment - KOSPI/KOSDAQ indices
* StockIndexDetailFragment - historical index analysis
* ProfileFragment - user profile and settings
* ChartViewController - MPAndroidChart integration

Layer 8: UI Layer - Activities

* MainActivity - primary navigation coordinator
* SplashActivity - app launch and cookie validation
* SignInActivity, SignUpActivity - authentication
* SetPortfolioActivity - portfolio configuration

### 2.2.2 Backend

#### 2.2.2.1 Backend Class Diagram

* You can check informations of Viewset and Serializer classes in ~~~:8000/redoc page.
* We didn't add methods of models.

![Daily Insight Diagrams-BE_class drawio](https://github.com/user-attachments/assets/3117c693-dd3c-4643-a5ed-90b1bfd10a71)

**Models**
* User - authentication and profile management

**Views Layer (API Endpoints)**
* APIView - core operations (health, data reload, stock overview/reports, company list) 
* User API - authentication (CSRF, login, signup, preferences, portfolio)
* MarketIndex API - KOSPI/KOSDAQ data and LLM summaries
* Articles API - top news articles

**Services**
* S3 Services (S3ClientFactory, BaseBucekt, FinanceBucket) - AWS S3 data retrieval
* Store

**Crawlers**
* Finance Crawler - stock prices and financial data
* Market Index Crawler - KOSPI/KOSDAQ data
* Articles Crawler - news scraping
* LLM Caller

#### 2.2.2.2 Database Model Diagram (ERD)
![MnA_MySQL](https://github.com/user-attachments/assets/f596cd8e-6bbf-46ab-b84e-a28e32714368)

This diagram shows the MySQL database schema with 4 main tables:

**User:**

id (PK), password, name (unique), portfolio (JSON), refresh_token

**Style (deprecated):**

id (PK), user_id (FK), interests (JSON), strategy (JSON), create_at
One-to-many relationship with User
Stores user preferences and investment approach

**RecommendationBatches (deprecated):**

Batch container with market_date, risk_profile, level, audience, regime
Metadata: source, model_id, inputs_hash, prompt_version, notes (JSON)
Unique constraint: (date, profile, level, industry, audience)

**RecommendationItems (deprecated):**

Individual recommendations with batch_id (FK), rank, ticker, name
news (JSON), reason (JSON), expected_direction
conviction, score, score_breakdown (JSON)
Cascade delete when batch is removed
Unique constraints: (batch, rank) and (batch, ticker)

### 2.2.3 S3

```
swpp-12-bucket/
├── company-profile/
│   └── year={YYYY}/
│       └── month={MM}/
│           └── market={kospi|kosdaq}/
│               └── {date}.parquet                 # A. Company Profile
│
├── stock-indices/
│   └── year={YYYY}/
│       └── month={MM}/
│           └── day={DD}/
│               └── {KOSPI|KOSDAQ}.json            # B. Stock Indices
│
├── price-financial-info/
│   └── year={YYYY}/
│       └── month={MM}/
│           └── market={kospi|kosdaq}/
│               └── {date}.parquet                 # C. Price & Financial Info
│
├── price-financial-info-instant/
│   └── year=2025/
│       └── month={MM}/
│           └── {date}.json                        # D. Instant Price & Financial Info
│
├── news-articles/
│   └── year={YYYY}/
│       └── month={MM}/
│           └── day={DD}/
│               └── multi_section_top100.json      # E. News Articles
│
├── llm-output/
│   ├── market-index-overview/
│   │   └── year={YYYY}/
│   │       └── month={MM}/
│   │           └── {date}.json                    # F. LLM Market/Index Overview
│   │
│   └── company-overview/
│       └── year={YYYY}/
│           └── month={MM}/
│               └── {date}.json                    # G. LLM Company Overview
```

#### 2.2.3.1 Company Profile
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

#### 2.2.3.2 Stock Indices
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

#### 2.2.3.3 Price & Financial Info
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

#### 2.2.3.4 Price & Financial Info Instant
**S3 Path**  
`s3://swpp-12-bucket/price-financial-info-instant/year={YYYY}/month={MM}/{date}.parquet`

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

#### 2.2.3.5 News Articles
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

#### 2.2.3.6 LLM Output | Market & Index Overview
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

#### 2.2.3.7 LLM Output | Company Overview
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

# 2.3 Implementation Details

This section describes the backend implementation details, including key API endpoints, data formats, and crawling schedules.

## 2.3.1 Market Index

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

## 2.3.2 Article Crawler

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

1. **Data preparation after the market ends**
   - `price-financial-info` updated at 19:00 KST each trading day.
   - `stock-indices` updated at 19:00 KST each trading day.
   - `company-profile` updated at 19:00 KST first trading day of each month.
   - Crawled data stored in S3.

2. **Morning aggregation**
   - `news-articles` updated at 06:00 KST each trading day.
   - `llm_caller_rag.py` aggregate:
     - Market index summary  
     - Daily news digest  
     - Latest financial data  
   - Using RAG and HyDE, `llm_caller_rag.py` generates:
     - Market conditions and index overview
     - Technical, fundamental, and summary analysis for individual stocks
   - LLM output stored in S3.

3. **Frontend request**
   - When the user opens the app, the frontend requests data using the following two endpoints:
     - `api/company-list`
     - `api/overview/{ticker}`
   - The backend retrieves the latest processed results from S3 as needed and returns them through these two endpoints.

## 2.3.7 Security & Logging

- **Secret Handling:**  
  - No plaintext AWS keys in crontab.  
  - Use IAM Role (preferred) or `.env` loaded via `source` in cron job.  
- **Logging:**  
  - All cron outputs redirected:  
    - `>> /home/ec2-user/crawler.log 2>&1`  
    - `>> /home/ec2-user/marketindex.log 2>&1`  
  - Logs rotated weekly; sensitive data redacted.

## 2.3.8 RAG & HyDE Enhanced LLM Implementations

<img alt="llm_structure" src="https://github.com/user-attachments/assets/15b6220a-368e-4ddb-aa6b-552b00bb8e49" />

This module implements a domain-specific Retrieval-Augmented Generation (RAG) pipeline tailored for the Korean equity market. The system integrates structured market data, company fundamentals, daily news, and investment-book knowledge to generate consistent, analyst-grade insights.

### 2.3.8.1 Domain-Specific RAG Architecture
The pipeline uses market-specific inputs rather than generic text retrieval:

- KOSPI/KOSDAQ technical indicators (RSI, momentum, volatility, drawdown)  
- Company fundamentals and valuation metrics (PER, PBR, ROE, EPS, etc.)  
- Short- and long-term price structures  
- Company profile information from S3  
- Vectorized investment-book excerpts (Bogle, Minervini, Lynch, O’Shaughnessy)  

This domain-aligned context ensures that the LLM’s reasoning reflects actual market structure, established investment principles, and quant frameworks.

### 2.3.8.2 HyDE-Optimized Retrieval
To improve retrieval precision, the system uses HyDE (Hypothetical Document Embeddings):

1. The LLM generates a hypothetical market or stock analysis document.  
2. This synthetic text is embedded and used to query the vector database.  
3. Retrieved passages closely match the analytical intent rather than surface keywords.  

HyDE enables high-quality semantic retrieval, producing outputs that naturally reflect investment discipline such as trend interpretation, factor logic, and risk framing.

### 2.3.8.3 Two-Stage RAG Pipeline

#### 1) LLM Call 1 — Market Analysis RAG
Combines market indicators, daily news, and book-based context to produce:

- Market regime assessment (risk-on / neutral / risk-off)  
- Sentiment summaries for KOSPI and KOSDAQ  
- A structured JSON market overview  

#### 2) LLM Call 2 — Stock Analysis RAG
Executed in parallel for hundreds of tickers.  
Inputs include:

- Market-regime JSON  
- Company fundamentals and technical structures  
- News headlines  
- HyDE-retrieved investment-book context  

Outputs follow a unified schema containing fundamental analysis, technical analysis, a directional label, and a consolidated diagnostic.

## 2.3.9 Techniques
- Backend's shared memory caching and reloader
- RAG with Hypothetical Document Embeddings

# 3. Testing

## 3.1 Testing Plan

### 3.1.1 Backend: Django MVC
- **Model Layer**: Business logic, database operations, data validation
  - Target: 95%+ coverage
  - Focus: S3 integration, API models, authentication logic
  
- **View Layer**: API endpoints, request/response handling
  - Target: 95%+ coverage
  - Focus: All REST endpoints, error handling, authentication

- **Controller/Services**: Business logic, data processing
  - Target: 90%+ coverage
  - Focus: Article services, recommendation logic, market data processing

### 3.1.2 Frontend: Android (Kotlin)
- **Architecture**: TBD (To Be Determined by frontend team)
- **Testing Status**: TODO - Template ready for frontend developers
- **Planned Coverage**: 80%+ (industry standard for mobile)
- **Timeline**: Starting soon (frontend team will implement)

**Overall Coverage Goal: 90%+**
- Rationale: Balance between reliability and development speed
- Critical modules (authentication, S3, API) require 95%+
- Backend-first approach: Achieve backend coverage before frontend implementation

## 3.2 Backend Testing Results

Overall Coverage: **99%** (Backend Only)

### 3.2.1 Backend Coverage by Architecture Layer

#### Model Layer (100%)

| Module | Lines | Miss | Coverage | Status |
|--------|-------|------|----------|--------|
| apps/api/models.py | 57 | 0 | 100% | PASS |
| apps/user/models.py | 15 | 0 | 100% | PASS |
| S3/__init__.py | 31 | 0 | 100% | PASS |
| S3/base.py | 105 | 0 | 100% | PASS |
| S3/finance.py | 47 | 0 | 100% | PASS |

#### View Layer (98%+)

| Module | Lines | Miss | Coverage | Status |
|--------|-------|------|----------|--------|
| apps/api/views.py | 370 | 1 | 99% | PASS |
| apps/articles/views.py | 57 | 0 | 100% | PASS |
| apps/MarketIndex/views.py | 116 | 1 | 99% | PASS |
| apps/user/views.py | 124 | 2 | 98% | PASS |
| decorators/require_auth.py | 48 | 0 | 100% | PASS |
| decorators/default_error_handler.py | 11 | 0 | 100% | PASS |

#### Controller/Service Layer (99%+)

| Module | Lines | Miss | Coverage | Status |
|--------|-------|------|----------|--------|
| apps/articles/services.py | 42 | 0 | 100% | PASS |
| apps/articles/crawler_main.py | 271 | 3 | 99% | PASS |
| apps/api/recommendations/general.py | 41 | 0 | 100% | PASS |
| apps/api/recommendations/personalized.py | 52 | 0 | 100% | PASS |
| apps/api/articles/top.py | 46 | 0 | 100% | PASS |
| apps/MarketIndex/stockindex_manager.py | 242 | 0 | 100% | PASS |

#### User Management Layer (99%+)

| Module | Lines | Miss | Coverage | Status |
|--------|-------|------|----------|--------|
| apps/user/views.py | 124 | 2 | 98% | PASS |
| apps/user/tests.py | 150 | 2 | 99% | PASS |
| apps/user/info/tests.py | 178 | 0 | 100% | PASS |
| apps/user/style/tests.py | 80 | 0 | 100% | PASS |
| apps/user/style/page.py | 27 | 0 | 100% | PASS |
| apps/user/style/root.py | 49 | 0 | 100% | PASS |
| apps/user/info/name.py | 43 | 0 | 100% | PASS |
| apps/user/info/password.py | 34 | 0 | 100% | PASS |
| apps/user/info/profile.py | 47 | 0 | 100% | PASS |
| apps/user/info/portfolio.py | 35 | 0 | 100% | PASS |
| apps/user/models.py | 15 | 0 | 100% | PASS |

#### Utility Layer (100%)

| Module | Lines | Miss | Coverage | Status |
|--------|-------|------|----------|--------|
| utils/debug_print.py | 4 | 0 | 100% | PASS |
| utils/for_api.py | 26 | 0 | 100% | PASS |
| utils/get_llm_overview.py | 10 | 0 | 100% | PASS |
| utils/instant_data.py | 114 | 0 | 100% | PASS |
| utils/pagination.py | 12 | 0 | 100% | PASS |
| utils/store.py | 25 | 0 | 100% | PASS |
| utils/time.py | 3 | 0 | 100% | PASS |
| utils/token_handler.py | 20 | 0 | 100% | PASS |
| utils/validation.py | 31 | 0 | 100% | PASS |

### 3.2.2 Module Summary

| Module | Total Lines | Coverage | Status |
|--------|-------------|----------|--------|
| **S3** | 183 | 100% | PASS |
| **utils** | 245 | 100% | PASS |
| **decorators** | 61 | 100% | PASS |
| **apps/api** | 607 | 99% | PASS |
| **apps/articles** | 379 | 99% | PASS |
| **apps/MarketIndex** | 367 | 99% | PASS |
| **apps/user** | 804 | 99% | PASS |
| **TOTAL** | 2646 | 99% | PASS |
<img width="200" height="120" alt="image" src="https://github.com/user-attachments/assets/a3195f50-04f2-446e-91b6-11047e779d8c" />
<img width="274" height="120" alt="image" src="https://github.com/user-attachments/assets/1a8c8a0e-92c7-4863-855f-66febcc92509" />
<img width="334" height="120" alt="image" src="https://github.com/user-attachments/assets/1cccda17-cd6e-4397-84a1-80ca5f112db5" />
<img width="126" height="120" alt="image" src="https://github.com/user-attachments/assets/86f8b2be-3ca2-4a00-aef4-9d21531b208d" />
<img width="270" height="120" alt="image" src="https://github.com/user-attachments/assets/d49dc282-f278-45e7-a416-92afe07f5203" />
<img width="202" height="120" alt="image" src="https://github.com/user-attachments/assets/df03c501-8ebc-4dcc-b89a-0ddffd650c00" />
<img width="429" height="120" alt="image" src="https://github.com/user-attachments/assets/2af8718e-6076-429b-ba95-65b34a1f8eb6" />

### 3.2.3 Test Statistics

- **Total Tests**: 584 tests
- **Passing**: 584 tests (100%)
- **Failing**: 0 tests
- **Test Execution Time**: ~67 seconds
- **Test Files**: 25+ files

### 3.2.4 Test Organization

- **Total Tests**: 584 tests (100% passing)
- **Test Structure**: 
  - Unit tests: 452 tests (individual component testing)
  - Integration tests: 132 tests (end-to-end API and service testing)
- **Execution Time**: ~67 seconds (Unit: ~30s, Integration: ~37s)
- **Test Files**: 31 test modules

**Unit Tests (452 tests)**
- S3, Utils, Decorators, User, MarketIndex, Articles, API unit tests
- Focus: Individual components, methods, and functions
- Execution: ~30 seconds
- Status: All passing

**Integration Tests (132 tests)**
- Location: `apps/api/tests/integration/`, `projecttests/integration/`
- Focus: End-to-end workflows, API endpoints, service integration
- Execution: ~37 seconds
- Status: All passing

### 3.2.5 Test Coverage Details

**Critical Modules (100% Coverage)**
- S3 integration
- User authentication and management
- API endpoints and views
- Article services
- Decorators and utilities

**Near-Perfect Coverage (98-99%)**
- Article crawler (99% - boto3 import at module load time)
- MarketIndex views (99%)
- User views (98%)
- API views (99%)

### 3.2.6 Excluded from Coverage

**Configuration (`.coveragerc`):**
```ini
[run]
omit = 
    */tests/*
    */migrations/*

[report]
exclude_lines =
    pragma: no cover
    if __name__ == .__main__.:
    def __repr__
    raise AssertionError
    raise NotImplementedError
```

**Excluded Files/Patterns:**
- `*/tests/*`: All test files
- `*/migrations/*`: Django auto-generated migration files

**Excluded Code Patterns:**
- `if __name__ == "__main__":` blocks (CLI entry points)
- `pragma: no cover` marked code
- `__repr__` methods
- Exception raising for abstract methods

**Result:**
- Coverage calculation focuses on production code only
- Test files themselves are excluded from coverage metrics
- CLI entry points and boilerplate code excluded
- Total measured: 2646 lines of production code

## 3.3 Android Testing Results

### 3.3.1 Unit Test Coverage (Kover)

Overall Coverage: **9.9%** (Line), **12.2%** (Instruction)

#### Data Layer (DTO/Model) - 89%+

| Module | Lines | Miss | Coverage | Status |
|--------|-------|------|----------|--------|
| data.dto | 162 | 18 | 88.9% | PASS |
| data.model | 1 | 0 | 100% | PASS |
| model | 57 | 4 | 93% | PASS |
| utils | 1 | 0 | 100% | PASS |

#### Data Layer (Repository/Database) - 0~17%

| Module | Lines | Miss | Coverage | Status |
|--------|-------|------|----------|--------|
| data | 83 | 69 | 16.9% | LOW |
| data.database | 331 | 311 | 6% | LOW |
| data.datastore | 5 | 5 | 0% | NONE |
| data.network | 84 | 84 | 0% | NONE |
| data.repository | 25 | 25 | 0% | NONE |

#### UI/ViewModel Layer - 0~22%

| Module | Lines | Miss | Coverage | Status |
|--------|-------|------|----------|--------|
| ui.common | 23 | 18 | 21.7% | LOW |
| ui.common.chart | 186 | 184 | 1.1% | LOW |
| ui.detail | 509 | 467 | 8.3% | LOW |
| ui.marketindex | 273 | 272 | 0.4% | LOW |
| ui.profile | 78 | 78 | 0% | NONE |
| ui.sign | 347 | 296 | 14.7% | LOW |
| ui.start | 31 | 31 | 0% | NONE |
| ui.stock | 153 | 128 | 16.3% | LOW |
| ui.userinfo | 160 | 159 | 0.6% | LOW |

### 3.3.2 Instrumented Test Coverage (JaCoCo)

Overall Coverage: **18%** (Instruction), **9%** (Branch)

#### High Coverage Modules

| Module | Lines | Miss | Coverage | Status |
|--------|-------|------|----------|--------|
| di | 10 | 0 | 100% | PASS |
| data.repository | 13 | 1 | 92% | PASS |
| ui.common | 15 | 4 | 75% | PASS |
| ui.stock | 89 | 38 | 69% | PASS |
| data.datastore | 7 | 2 | 59% | PARTIAL |
| ui.common (root) | 16 | 3 | 71% | PASS |

#### Medium Coverage Modules

| Module | Lines | Miss | Coverage | Status |
|--------|-------|------|----------|--------|
| data.network | 35 | 12 | 46% | PARTIAL |
| data.database | 118 | 52 | 44% | PARTIAL |
| data | 31 | 4 | 37% | PARTIAL |
| ui.marketindex | 123 | 20 | 34% | PARTIAL |
| ui.start | 11 | 4 | 34% | PARTIAL |

### 3.3.3 Module Summary

| Module | Unit Test (Line) | Instrumented (Line) | Status |
|--------|------------------|---------------------|--------|
| **data.dto** | 88.9% | 8% | PASS |
| **model** | 93% | 0% | PASS |
| **data.model** | 100% | 0% | PASS |
| **utils** | 100% | 0% | PASS |
| **di** | 0% | 100% | PASS |
| **data.repository** | 0% | 92% | PASS |
| **ui.stock** | 16.3% | 69% | PARTIAL |
| **ui.marketindex** | 0.4% | 34% | PARTIAL |
| **data.network** | 0% | 46% | PARTIAL |
| **data.database** | 6% | 44% | PARTIAL |
<img width="1512" height="661" alt="image" src="https://github.com/user-attachments/assets/56b153df-c9b9-4308-a1c5-2fffac8a7987" />
<img width="1135" height="471" alt="image" src="https://github.com/user-attachments/assets/14505bdb-e74b-48b2-8c25-d5a0d9c0bbca" />

### 3.3.4 Test Statistics

- **Total Tests**: 452 tests (Unit: 444, Instrumented: 8)
- **Passing**: 452 tests (100%)
- **Failing**: 0 tests
- **Test Execution Time**: Unit ~3.9s, Instrumented ~31s
- **Test Files**: 32 files (Unit: 28, Instrumented: 4)

### 3.3.5 Test Organization

- **Total Tests**: 452 tests (100% passing)
- **Test Structure**:
  - Unit tests: 28 files (444 tests)
  - Instrumented tests: 4 files (8 tests)
- **Execution**: 
  - Unit: `./gradlew testDebugUnitTest`
  - Instrumented: `./gradlew connectedDebugAndroidTest`
- **Coverage Report**: 
  - Unit: `./gradlew koverHtmlReportDebug`
  - Instrumented: `./gradlew createDebugAndroidTestCoverageReport`

### 3.3.6 Test Coverage Details

**Well-Tested by Unit Tests (90%+ Coverage)**
- data.dto: DTO serialization/deserialization
- model: Business logic models
- data.model: Domain model classes
- utils: Utility extension functions

**Well-Tested by Instrumented Tests (50%+ Coverage)**
- di: Dependency injection (ServiceLocator)
- data.repository: Repository pattern implementation
- ui.common: Shared UI utilities
- ui.stock: Stock list UI components

**Low Coverage Modules (Reason)**
- ui.detail, ui.profile: Complex UI requiring more test scenarios
- data.network: Retrofit interface (mostly auto-generated)
- ui.common.chart: MPAndroidChart library dependency