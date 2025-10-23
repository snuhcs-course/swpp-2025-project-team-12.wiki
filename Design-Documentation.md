# 1. Document Revision History
| Version | Date | Description |
|---------|------|-------------|
| 1.0 | 2025.09.30 | Initial version |
| 1.1 | 2025.10.04 | Modified system design |
| 1.2 | 2025.10.18 | Complemented system design |

# 2. System Design
## 2.1 Wireframe & UI Concept
* Wireframe (Figma, ver2, 2025-10-23)<br>https://www.figma.com/design/qR5HAbPgTrb86ZF6VRYrDv/Daily-Insight?node-id=362-1957&p=f&t=mFJqcjNtjxRn3osW-0
* Wireframe (Figma, ver1, 2025-09-30)<br>https://www.figma.com/design/qR5HAbPgTrb86ZF6VRYrDv/Daily-Insight?node-id=0-1&t=lYIyDc2YpFwKbLIk-1
### 2.1.1 Color Palette 
Ver 2 (Concept: Modern Black & White)
* Primary: #2C2C2C Light Black <br>
* Secondary: #000000 Black <br>
* Tertiary: #F5F5F5 Grey <br>
* Background: #FFFFFF White <br>
* Text: Black #000000, Red #E0144C, Blue #2563EB <br>

Ver 1 (Concept: Ocean Blue)
* Primary: #50CAFF <br>
* Secondary: #5DE7FF <br>
* Tertiary: #93FFFF <br>
* Background: #EEF2F3 <br>
* Text: Black #000000, Red #F40000, Blue #0019F4 <br>

## 2.2 Service Architecture
### 2.2.1 Overview (2025-09-30 ver1)
![SWPP team12 service architecture](https://github.com/user-attachments/assets/51c36eac-412e-43db-8a7d-2a5d9e7ae14c)

### 2.2.2 Components & Data Flow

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

## 2.3 Data Model & Class Diagram
The diagram below summarizes core domain models and relations.


<img width="720" height="649" alt="image" src="https://github.com/user-attachments/assets/26fd3282-07f1-4ff2-a742-c3ddad2264f0" />

### 2.3.1 Entities (concise)
**User**
* id: uuid, email: string, name: string
* interests: list<string>
* risk_profile: enum {Aggressive, Balanced, Safe}
* created_at: datetime, updated_at: datetime
***

**Recommendation**
* id: uuid, user_id: uuid | null (null → general)
* ticker: string, reason: string, links: list<NewsRef>
* date: date, type: enum {general, personalized}
* expected_direction: enum {up, neutral, down}
* confidence: float (0.0–1.0) ← used in quality evaluation
* regime: enum {risk_on, neutral, risk_off}
***

**NewsRef**
* title: string, url: string, source: string, published_at: datetime 
***

**StockInfo**
* ticker: string, name: string, market: string (KOSPI|KOSDAQ), industry: string
***

**PriceFinancialInfo**
* Time-stamped metrics (daily snapshot):
* close, change, change_rate, market_cap, BPS, PER, PBR, EPS, DPS, DIV, ROE, ...
***

**MarketIndex (Aggregates)**
* index: string (KOSPI|KOSDAQ), date: date
* open, high, low, close, volume
* Precomputed stats: 30d_high/low/avg, 52w_high/low, data_points
***

**MarketSentimentReport (planned)**
* asof_date: date, per-index label/confidence, drivers/risks summary
***

2.3.2 Relations
* User 1 — N Recommendation (personalized only; general recs have user_id = null)
* Recommendation 1 — 1 StockInfo (aggregation)
* StockInfo 1 — 1 PriceFinancialInfo (latest snapshot joined by ticker+date)
* Recommendation * — * NewsRef (cited sources)
Naming consistency: use PriceFinancialInfo, field type datetime (lowercase) across docs.

# 2.4 Implementation Details

This section describes the backend implementation details, including key API endpoints, data formats, and crawling schedules.

---

### 2.4.1 Market Index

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

---

### 2.4.2 Article Crawler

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

---

## 2.4.3 Price Financial Crawler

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

---

## 2.4.4 Company Profile Crawler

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

---

## 2.4.5 Summary of Crawling Schedule

| Crawler | Schedule (KST) | Frequency | Target | S3 Path |
|----------|----------------|------------|---------|----------|
| **Article Crawler** | 06:00 | Daily | Financial news articles | `articles/{YYYYMMDD}.json` |
| **Price/Financial Crawler** | 19:00 | Trading days | Price & financial ratios | `price-financial-info/...` |
| **Company Profile Crawler** | 19:00 | First trading day each month | Corporate info | `company-profile/...` |

---

## 2.4.6 Integration with Recommendation System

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

---

## 2.4.7 Security & Logging

- **Secret Handling:**  
  - No plaintext AWS keys in crontab.  
  - Use IAM Role (preferred) or `.env` loaded via `source` in cron job.  
- **Logging:**  
  - All cron outputs redirected:  
    - `>> /home/ec2-user/crawler.log 2>&1`  
    - `>> /home/ec2-user/marketindex.log 2>&1`  
  - Logs rotated weekly; sensitive data redacted.

---

# 3. testing plan (starting from iteration 3)
## 3.1 Development Testing
### 3.1.1 Frontend (Android)
### 3.1.2 Backend (Django REST)
## 3.2 Acceptance Testing