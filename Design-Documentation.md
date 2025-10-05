# 1. Document Revision History
| Version | Date | Description |
|---------|------|-------------|
| 1.0 | 2025.09.30 | Initial version |
| 1.1 | 2025.10.04 | Modified system design |

# 2. System Design
## Wireframe
wireframe from Figma <br>
finished on 09/30 (ver1) <br>
https://www.figma.com/design/qR5HAbPgTrb86ZF6VRYrDv/Daily-Insight?node-id=0-1&t=lYIyDc2YpFwKbLIk-1 <br>


## Color
concept: ocean blue
- primary color: \#50CAFF
- secondary color: \#5DE7FF
- tertiary: \#93FFFF
- background color: \#EEF2F3
- text color: black \#000000, red \#F40000, blue \#0019F4

## service architecture
### 2025-09-30 (ver1)
![SWPP team12 service architecture](https://github.com/user-attachments/assets/51c36eac-412e-43db-8a7d-2a5d9e7ae14c)

## Implementation Details

### Backend

#### Market Index
* Endpoint: `/marketindex/stockindex/latest`
* Request(GET)
* Response
```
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

* Endpoint: `stockindex/history/{index_type}/?days={days}`
* Request(GET)
* Response
```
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

* Endpoint: `stockindex/summary/`
* Request(GET)
* Response
```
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

#### Article Crawler
* Endpoint: /articles/{YYYYMMDD}/
* Request (GET)
* Response
```
[
  {
    "title": "올트먼과 손잡은 이재용·최태원···삼성·SK, 오픈AI 초대형 데이터센터 구축 ‘스타게이트’ 참여한다 - 경향신문",
    "url": "https://www.khan.co.kr/article/202510011846001",
    "source": "khan",
    "published_at": "Wed, 01 Oct 2025 09:46:00 GMT",
    "fetched_at": "2025-10-02T00:43:44.511825+09:00",
    "content": "공유하기 카카오톡 페이스북 X URL 복사 이메일 보기 설정 글자 크기 보통 크게 아주 크게 컬러 모드 라이트 다크 베이지 그린 컬러 모드 라이트 다크 베이지 그린 본문 요약 삼성그룹과 SK그룹이 오픈AI가 주도하는 초대형 글로벌 인공지능 데이터센터 구축 프로젝트 '스타게이트'에 참여한다. (...)
    "content_length": 3504
  }
]
```

#### Price Financial Crawler

* DataBase Path: f"s3://{bucket}/price-financial-info/year={year}/month={month}/market={market}/{date}.parquet"
* Storage format: Pandas DataFrame
* Fetch routine schedule: On trading days at 19:00 KST (UTC+9)
* JSON conversion example
```
[
    {
        "ticker":"095570",
        "name":"AJ네트웍스",
        "market":"KOSPI",
        "industry":"일반서비스",
        "close":4310,
        "change":35,
        "change_rate":0.82,
        "market_cap":195039391290,
        "BPS":9902.0,
        "PER":8.89,
        "PBR":0.44,
        "EPS":485.0,
        "DIV":6.26,
        "DPS":270.0,
        "ROE":0.048980004
    }
]
```

#### Company Profile Crawler

* DataBase Path: f"s3://{bucket}/company-profile/year={year}/month={month}/market={market}/{date}.parquet"
* Storage format: Pandas DataFrame
* Fetch routine schedule: On the first trading day of each month at 19:00 KST (UTC+9)
* JSON conversion example
```
[
    {
        "ticker":"095570",
        "explanation":"동사는 2000년 OA기기 및 산업용 특수장비의 대여, 판매를 목적으로 설립되어 2013년 아주엘앤에프홀딩스와 합병 후 27개의 종속기업을 보유함. 파렛트, IT솔루션기기, 산업안전장비 렌탈과 베트남 냉장·냉동창고 임대, 유류도소매, H\/W 유통이 주요 사업임. 모바일, 서빙로봇, 키오스크 렌탈을 신규 런칭하고, 전국 유통망을 통해 판매와 유지보수로 로봇시장 입지를 강화하고 있음."
    }
]
```

# 3. testing plan (starting from iteration 3)