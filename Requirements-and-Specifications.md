# 1. Document Revision History

| Version | Date | Description |
|---------|------|-------------|
| 1.0 | 2025.09.30 | initial version |
| 1.1 | 2025.10.04 | added all contents |
| 1.2 | 2025.10.18 | added explanation of recommendation feature |
| 1.3 | 2025.11.02 | updated Figma Wireframe to Ver 2 |

# 2. Project Abstract
Recently, public interest in stock investing has surged, creating an environment where anyone can easily participate in the market. However, individual investors face a major challenge: it is extremely difficult to filter and interpret the overwhelming flow of information—from countless news articles and complex financial statements to volatile stock price data. This information asymmetry and the high barrier to analysis often prevent individuals from making sound investment decisions.

This project aims to address that challenge by leveraging Large Language Model (LLM) technology. By automatically analyzing massive datasets, we will build a recommendation system that delivers clear, AI-driven insights every morning before the market opens. This system will save users significant time and effort while enabling them to make more informed judgments based on objective, systematically analyzed data.

The importance of this project lies in lowering the entry barrier to the complex stock market. By providing reliable and easy-to-understand AI analysis, it empowers a broader range of people to engage in thoughtful and responsible investing.

# 3. Customer
Our primary customers are individual investors who are interested in stock trading but find it difficult to analyze daily market information. More specifically, this includes:
- Individuals overwhelmed by the vast amount of market news and data but unsure which information truly matters
- Those who want to quickly understand complex financial statements and company information
- Investors who value having objective, structured analysis delivered before the market opens to guide their daily decision-making

# 4. Competitive Landscape
<img alt="Image" src="https://github.com/user-attachments/assets/fb09524e-86b0-4030-b286-5d7cd0f9bbfe" />

Compared to other financial advisory and market analysis services, Daily Insight is a unique platform where users can access personalized stock and market recommendations through an easy-to-use interface.

In the competitive landscape, Daily Insight distinguishes itself both technically and service-wise. While existing services like Toss Securities and Seeking Alpha provide personalization and recommendations, they either require more effort from users (difficulty: Hard for Seeking Alpha) or lack ease of accessibility (Toss Securities is basic and easy but limited). Similarly, Moneytoring offers useful analysis, but the experience is more complex (Medium difficulty) and less intuitive for casual investors.
Daily Insight mitigates these issues by combining simplicity with breadth: it covers all three core services (personalized risk/sector analysis, custom stock recommendations, and market index analysis) without sacrificing user-friendliness. Where other platforms may overwhelm or restrict users, Daily Insight optimizes accessibility—ensuring valuable insights are available without requiring deep technical or financial expertise. Moreover, Daily Insight goes beyond just being a recommendation engine. It positions itself as a practical daily tool, empowering users with insights they can act on immediately. This balance of comprehensive coverage and ease of use makes it not only an advisory tool but also a gateway for smarter financial decision-making for a broader audience.

# 5. Functional Requirements
## 5.1 User Stories
### 5.1.1 Beginner Guidance
* User Story  
As a beginner investor, I want to receive light recommendations for entry-level stocks, so that I can lower the barrier to start investing.
* Acceptance Criteria  
**Given** that the user is new and has not set preferences, **when** the user opens the app in the morning, **then** the system should display a small set of basic recommendations with short guidance messages.
### 5.1.2 Market Research Assistance
* User Story  
As a market researcher, I want to receive stock recommendations based on summarized daily issues, so that I can save significant time compared to reading countless articles myself.
* Acceptance Criteria  
**Given** that the system has collected daily market news and financial data, **when** the user opens the app in the morning, **then** the app should display recommendations that reflect the analyzed issues.
### 5.1.3 Recommendation History
* User Story  
As a user, I want to review past stock recommendations in an organized list, so that I can track the flow and performance of previous suggestions.
* Acceptance Criteria  
**Given** that the user is logged in, **when** the user opens the history tab, **then** the system should show past recommendations with dates.
**Given** that the user has no past records, **when** the user opens the history tab, **then** the app should display a message “No recommendation history available.”
### 5.1.4 Market Condition Alerts
* User Story  
As a cautious investor, I want to receive a clear recommendation to hold off when the market is unfavorable, so that I can avoid unnecessary risks.
* Acceptance Criteria  
**Given** that overall market conditions are negative, **when** the user opens the app in the morning, **then** the system should show a message such as “Today, we recommend holding off from new investments due to unfavorable market conditions” and display no stock recommendations.
### 5.1.5 Detailed Explanations
* User Story  
As a proactive investor, I want to understand the detailed reasoning behind each recommendation, so that I can trust the AI’s decision and evaluate it myself.
* Acceptance Criteria  
**Given** that the user selects a stock from the recommendation list, **when** the user navigates to the detail page, **then** the app should display financial information and AI reasoning citing news and data sources.
**Given** that reasoning is unavailable, **when** the user navigates to the detail page, **then** the system should display a fallback message such as “Detailed analysis is not available today.”
### 5.1.6 Interest Update
* User Story  
As a flexible investor, I want to modify my investment interests frequently, so that I can receive updated personalized recommendations that match my current focus.
* Acceptance Criteria  
**Given** that the user is logged in and has already set initial interests, **when** the user updates their interests during the day, **then** the system should save the new preferences immediately but apply them to personalized recommendations starting from the next day’s update.
### 5.1.7 Guest Access
* User Story  
As a casual user who does not want to create an account, I want to access general stock recommendations without logging in, so that I can conveniently check today’s insights without sharing personal information.
* Acceptance Criteria  
**Given** that the user is not logged in, **when** the user opens the app in the morning, **then** the system should display general stock recommendations based on daily market analysis without requiring any sign-up or login process.
### 5.1.8 Personalized Recommendation
* User Story  
As a registered user, I want to receive personalized stock recommendations based on my interests and risk appetite, so that I can make better investment decisions.
* Acceptance Criteria  
**Given** that the system has collected daily market data and user preferences, **when** the user opens the app in the morning, **then** the app should show a personalized list of 5–10 stock recommendations
with clear reasoning and news references.

## 5.2 Good Recommendation Criteria (Revised for Tag-Based Personalization)
To define what makes a “good” recommendation in Daily Insight (tag-based):
* Precision@K: ratio of top-K recommended stocks that outperform KOSPI/KOSDAQ next-day returns.
* Tag Relevance: All personalized recommendations must match the user’s selected interest tags.
* Exposure Control: No duplication of the same issuer/share class within a day’s list.
* Explainability: each pick must include reasoning tied to relevant news and/or key financial metrics.
* Risk Control: when RSI/volatility (and similar regime signals) breach thresholds, switch to “Hold” mode instead of issuing new buy suggestions; show the reason.


These criteria ensure recommendations are accurate, strictly aligned with user-selected tags, and controlled against over-concentration, while remaining transparent and risk-aware.

# 6. Non-functional Requirements:
| | Requirement    | Description |
|-| ---------------|-------------|
|1| Recommendation Generation Latency | Since stock recommendation data is pre-collected every morning through scheduled web crawling and saved in S3 storage, real-time recommendation generation does not require significant computation time. The system can respond within 1–2 seconds per request |
|2| Safety | The application uses JWT tokens stored in secure, HTTP-only cookies. To prevent replay attacks, a refresh token mechanism is implemented, and all communications are enforced over HTTPS. Additionally, third-party authentication (Kakao, Naver, etc.) is supported to enhance user trust and convenience. | 
|3| Privacy | We collect only minimal user information, including basic profiles, areas of interest, and browsing patterns. User data is isolated, ensuring that no account can access or view another user's activity or preferences.| 
|4| Deployment | The application is deployed manually on AWS EC2 instances. Deployment versions are managed directly by the development team without CI/CD automation to ensure controlled and stable releases. | 
|5| Data Caching | To display pandas DataFrames and provide explanations quickly while managing memory, selected stock information is cached based on user access patterns using an LRU (Least Recently Used)–style caching algorithm implemented in FrontEnd level |


# 7. User Interface Requirements
## 7.1 Wireframe & UI Concept
* Wireframe (Figma, ver2, 2025-10-6)<br>https://www.figma.com/design/qR5HAbPgTrb86ZF6VRYrDv/Daily-Insight?node-id=362-1957&p=f&t=mFJqcjNtjxRn3osW-0
* Wireframe (Figma, ver1, 2025-09-30)<br>https://www.figma.com/design/qR5HAbPgTrb86ZF6VRYrDv/Daily-Insight?node-id=0-1&t=lYIyDc2YpFwKbLIk-1
### 7.1.1 Color Palette 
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

Ver 2
<img width="4275" alt="Slice 1" src="https://github.com/user-attachments/assets/d2dbecc7-6643-4b71-beb8-9509063b51d5" />


## 7.1.2 workflow (Screen Transitions)
The screen flow of Daily Insight proceeds as follows:
<img width="1280" height="720" alt="Data Flow Diagram Whiteboard in Dark Yellow Light Yellow Black Monochromatic Style (2)" src="https://github.com/user-attachments/assets/3a829152-9ce7-4518-96d4-d99ea021d4cd" />

1. **Start App**  
   - If a **valid refresh token** exists → move directly to **Home (List of Stock Recommendations)**.  
   - If the token is **invalid or absent** → go to **Sign in / up menu**.

2. **Sign in / up menu**  
   - User can choose either **Sign in** or **Sign up**.  
   - After successful login → move to **Home**.  
   - After successful sign-up → proceed to **Set Interests** → **Set Investment Style**, then move to **Home**.

3. **Home (List of Stock Recommendations)**  
   - Displays daily personalized recommendations.  
   - Navigation bar allows transitions to:  
     - **Recommendation History**  
     - **Index Information (KOSPI / KOSDAQ)**  
     - **My Profile**  
   - Selecting a stock item → opens **Stock Recommendation (Detail)** page.  
   - “No data” → triggers fallback screen (“No recommendation today”).

4. **Stock Recommendation (Detail)**  
   - Shows reasoning, related news, and financial information.  
   - **Return button** → back to **Home**.

5. **Recommendation History**  
   - Displays previous recommendation lists with corresponding dates.  
   - Selecting a past item → opens its detail page.  
   - **Return button** → back to **Home**.

6. **My Profile**  
   - Allows access to:  
     - **Edit Profile** (→ **Change Password**)  
     - **Re-select Interests**  
     - **Select Investment Style**  
     - **Settings** (→ **Set Notifications**)  
   - **Logout** → return to **Sign in / up menu**.

7. **Failure and Exceptional Cases**  
   - **Invalid token** → redirected to **Sign in / up menu**.  
   - **Network timeout or API failure** → show error popup with “Retry” option.  
   - **Empty data** → show “No recommendation today” fallback screen.  
   - **LLM reasoning unavailable** → display cached data with a “Partial Analysis” notice.

## 7.2 views

---

### 7.2.1 Splash / Start App
![image](https://github.com/user-attachments/assets/ff933ea3-2438-41e5-9dfd-b7ef5259daae)

* Automatically checks refresh token validity.  
* If valid → moves to **Home**.  
* If invalid → moves to **Sign in / up menu**.

**Failure Case Handling**
- Invalid or expired token (TOKEN_INVALID, TOKEN_EXPIRED) → Redirect to Sign in / up screen with toast message.  
- Snapshot not found or network timeout (SNAPSHOT_404, NETWORK_TIMEOUT) → Proceed to Home screen in “pending” mode with top error banner and Retry button.

---

### 7.2.2 Sign in / up Menu
![image](https://github.com/user-attachments/assets/9b22ead3-3b09-44b3-a07b-13ff8113b8c0)

* User selects **Sign in** or **Sign up**.  
* Provides quick access for guest mode in future extension.

**Failure Case Handling**
- Network failure → Inline error message (NETWORK_ERROR_SIGNIN) and Retry option.  
- Server 4xx/5xx errors → Temporary service banner + “Contact Support” link.

---

### 7.2.3 Sign in
![image](https://github.com/user-attachments/assets/1b4021b4-e83d-48b0-a16b-76c302fd5116)

- Input ID and password to log in.  
- On success → move to **Home**.

**Failure Case Handling**
- Invalid credentials (INVALID_CREDENTIALS) → Warning text under input field; show CAPTCHA after 3 failed attempts.  
- Server error (AUTH_5XX) → Top error banner and Retry option.  
- Rate limit exceeded (RATE_LIMIT) → Display remaining cooldown seconds before next attempt.

---

### 7.2.4 Sign up → Set Interests → Set Investment Style
![image](https://github.com/user-attachments/assets/eb03e76e-8814-4c77-b865-e9fe225a5484)
![image](https://github.com/user-attachments/assets/3093947c-1686-4862-b757-43206d587705)
![image](https://github.com/user-attachments/assets/2c36f947-6fda-40bd-9245-b7357e3077b9)

- Multi-step registration:  
  1. Create account (ID + password)  
  2. Choose interest tags (e.g., semiconductor, bio, finance)  
  3. Select investment style (aggressive, balanced, conservative)  
- On completion → move to **Home**.

**Failure Case Handling**
- Missing required fields (FORM_MISSING) → Highlight the missing field and show inline notice.  
- Duplicate ID or conflict (DUP_USER) → Error text under ID input field.  
- Network timeout → Temporarily save progress and show “Please retry” prompt.

---

### 7.2.5 Home (List of Stock Recommendations)
![image](https://github.com/user-attachments/assets/9033befb-1e68-4e65-96ae-aa14139ddb66)

- Default landing page after login.  
- Displays daily personalized recommendations based on user’s tags and risk style.  
- Navigation bar links to: **History**, **Index Info**, **My Profile**.  
- Pull down to refresh data.  
- Tap stock item → **Stock Recommendation Detail**.

**Failure Case Handling**
- Empty recommendation list → show “No recommendation today.”  
- Offline mode → Show offline banner and, if available, last cached list.  
- Outdated snapshot → Show “Last updated: YYYY-MM-DD HH:mm” timestamp banner.

---

### 7.2.6 Stock Recommendation (Detail)
![image](https://github.com/user-attachments/assets/846bfb69-cdbb-4e23-b3e9-7ec7c614662b)

- Displays detailed information for a selected stock.  
- The view contains multiple sections:  
  - **Stock header**: stock name, current price, and daily change (%)  
  - **Price chart**: line graph with selectable periods (1W / 3M / 6M / 1Y)  
  - **Market summary**: shows recent quarterly and annual performance data  
  - **Valuation metrics**: PE Ratio, Price to Book Value, Price to Cashflow, etc.  
  - **Dividend information**: payout ratio, yield, and latest ex-dividend date  

**User Interaction**
- Selecting a stock from the Home screen opens this view.  
- The period selector (1W / 3M / 6M / 1Y) dynamically updates the chart.  
- Scrolling reveals more financial details below the chart.  
- The back arrow button returns to the Home screen.
**Failure Case Handling**
- Missing news data (NEWS_EMPTY) → Hide news section and display “News data unavailable.”  
- Metrics load failure (METRIC_TIMEOUT) → Show metric skeleton view and message “Try again later.”  
- Incomplete chart data → Restrict selectable periods to available data range.

---

### 7.2.7 Recommendation History
![image](https://github.com/user-attachments/assets/ca4e0e2b-1288-4e7a-af31-a640d0413df2)

- Lists past recommendations chronologically.  
- Each item shows summary and recommendation date.  
- Tap item → detail view.

**Failure Case Handling**
- No history data → Display text “No recommendation history available.”  
- Missing snapshot for specific date (SNAPSHOT_MISSING) → Disable item and show tooltip explaining missing data.

---

### 7.2.8 Index Information (KOSPI / KOSDAQ)
![image](https://github.com/user-attachments/assets/543e0092-7b01-402d-842f-ad4a4b7c827b)
![image](https://github.com/user-attachments/assets/4f496136-7f85-4732-be18-ccde482c1d5b)

- Displays **KOSPI** and **KOSDAQ** indices together on a single screen.  
- Each index shows:
  - Current index value  
  - Daily change (absolute and percentage)  
  - Short textual summary  
- Tapping each index area opens a **detailed chart view** for that market.  

**Failure Case Handling**
- Delayed data (INDEX_DELAY) → Display badge “Data may not be real-time.”  
- API failure → Show placeholder chart skeleton and Retry button.

---

### 7.2.9 My Profile & Settings (Not Implemented yet)
<img width="206" alt="Android Compact - 11" src="https://github.com/user-attachments/assets/c940d111-fb47-46dc-a239-ce7e8bbe4d33" />
<img width="206" alt="Android Compact - 13" src="https://github.com/user-attachments/assets/0483eb3c-f4aa-48af-b489-3f65e5b2ecc5" />
<img width="206" alt="Android Compact - 12" src="https://github.com/user-attachments/assets/79c8c056-dead-4b2a-a62d-b3fe4a811bc0" />


- Displays user information and preferences.  
- Allows:  
  - **Edit Profile → Change Password**  
  - **Re-select Interests**  
  - **Select Investment Style**  
  - **Settings → Set Notifications**  
  - **Logout**
  - Manage daily notification options and account preferences.  
  - Delete account → confirmation popup before execution.

**Failure Case Handling**
- Save failure (PROFILE_SAVE_FAIL) → Roll back unsaved changes and show error banner.  
- Permission or session error → Prompt user to re-login via toast message and link.
- Notification permission denied → Show system settings link for enabling notifications.  
- Account deletion failure → Display “Deletion failed, please try again later” message and offer Retry or Contact Support options.

# 8. Testing Requirements

## 8.1 Testing Plan

### 8.1.1 Architecture and Testing Goal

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
- **Architecture**: TBD (To Be Determined)
- **Testing Status**: TODO - Frontend testing not yet implemented
- **Planned Coverage**: 80%+ (industry standard for mobile)

**Overall Coverage Goal: 90%+**
- Rationale: Balance between reliability and development speed
- Critical modules (authentication, S3, API) require 95%+
- Backend-first approach: Achieve backend coverage before frontend implementation

### 8.1.2 Who (Test Responsibility)

**Team Structure (6 members total)**

| Role | Name | Responsibility | Status |
|------|------|---------------|--------|
| **PM** | Mingyun | - Review test coverage reports<br>- Approve PRs based on coverage<br>- Define testing standards | ✅ Active |
| **Backend Developer** | **Jaemin** | - S3, utils, decorators<br>- apps/api, apps/articles<br>- apps/MarketIndex<br>- Maintain 90%+ coverage | ✅ Complete (95%) |
| **Backend Developer** | Donghoon | - apps/user module<br>- User authentication tests<br>- Profile management tests | ✅ Complete (97%) |
| **Frontend Developer** | Hyungseo | - Android UI components<br>- Integration tests | ⏳ TODO |
| **Frontend Developer** | Chanwoo | - Android UI components<br>- Integration tests | ⏳ TODO |
| **Frontend Developer** | Seunghyun | - Android UI components<br>- Integration tests | ⏳ TODO |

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
- ⏳ Android tests: Not yet implemented

### 8.1.3 When (Test Execution Strategy)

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

## 8.2 Testing Results (Current Status - Iteration 3)

### 8.2.1 Overall Coverage: **95%** (Backend Only)

**Note**: Frontend testing not yet implemented. Coverage statistics below reflect backend modules only.

### 8.2.2 Backend Coverage by Architecture Layer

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

#### Controller/Service Layer (94%+ ✅)

| Module | Lines | Miss | Coverage | Status |
|--------|-------|------|----------|--------|
| apps/articles/services.py | 42 | 0 | 100% | ✅ |
| apps/api/recommendations/general.py | 17 | 1 | 94% | ✅ |
| apps/api/recommendations/personalized.py | 29 | 15 | 48% | ⚠️ |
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

### 8.2.3 Module Summary

| Module | Total Lines | Coverage | Status |
|--------|-------------|----------|--------|
| **S3** | 178 | 99% | ✅ |
| **utils** | 90 | 100% | ✅ |
| **decorators** | 61 | 100% | ✅ |
| **apps/api** | 217 | 93% | ✅ |
| **apps/articles** | 285 | 95% | ✅ |
| **apps/MarketIndex** | 221 | 95% | ✅ |
| **apps/user** | 593 | 97% | ✅ |

### 8.2.4 Test Statistics

- **Total Tests**: 459 tests
- **Passing**: 420 tests (91.5%)
- **Failing**: 39 tests (8.5% - mostly integration tests requiring live S3 data)
- **Test Execution Time**: ~33 seconds
- **Test Files**: 15+ files

**Note on Failing Tests**: Most failures are due to:
1. Missing S3 data for recent dates (integration tests expecting live data)
2. API authentication requirements (personalized endpoints)
3. These are expected failures for integration tests without live infrastructure

### 8.2.5 Coverage by Test Type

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

### 8.2.6 Excluded from Coverage

**By Design:**
- `apps/articles/crawler_main.py`: 93% (CLI tool, `__main__` block excluded)
- `apps/MarketIndex/stockindex_manager.py`: 95% (CLI `__main__` block excluded)
- `manage.py`: Django boilerplate
- `*/migrations/*`: Auto-generated files
- `*/__pycache__/*`: Compiled bytecode

**Lower Priority:**
- `apps/api/recommendations/personalized.py`: 48% (backend logic incomplete, will improve in next iteration)

## 8.3 Test Types and Methodology

### 8.3.1 Unit Tests (Primary)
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

### 8.3.2 Integration Tests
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

### 8.3.3 Mock Testing Strategy
- **S3 Operations**: Mock boto3 client to avoid real AWS calls
- **External APIs**: Mock requests library for news/market data
- **Database**: Use Django test database (automatic cleanup)
- **Time-Dependent Code**: Mock datetime for deterministic tests
- **File I/O**: Mock file operations for speed

## 8.4 Test Execution Commands

### 8.4.1 Running Tests Locally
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

### 8.4.2 Running Specific Test Categories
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

## 8.5 Quality Gates and Standards

### 8.5.1 Pre-Merge Checklist
- [ ] All unit tests pass locally
- [ ] Coverage ≥ 90% for new code
- [ ] No new linting errors
- [ ] Code review approved by PM
- [ ] Integration tests pass (or failures documented)

### 8.5.2 Coverage Standards by Module Type
- **Critical Modules** (S3, Authentication, API): 95%+ required
- **Business Logic** (Services, Models): 90%+ required
- **Views/Controllers**: 90%+ required
- **Utilities**: 95%+ required
- **CLI Tools**: 80%+ acceptable (main blocks excluded)

## 8.6 Known Issues and Future Improvements

### 8.6.1 Current Limitations
1. **Integration Test Failures**: Some tests fail due to missing live S3 data
   - Solution: Mock S3 data or ensure test data exists
   
2. **Manual Test Execution**: No CI/CD automation yet
   - Planned: GitHub Actions in future iterations

3. **Frontend Testing**: Not yet implemented
   - Planned: Start in Iteration 4

4. **Personalized Recommendations**: Lower coverage (48%)
   - Reason: Backend logic incomplete
   - Planned: Improve in next iteration

### 8.6.2 Future Testing Goals (Post-Iteration 3)
- [ ] Achieve 95%+ overall backend coverage
- [ ] Implement Android frontend tests (Kotlin)
- [ ] Add E2E tests (Espresso for Android)
- [ ] Set up CI/CD pipeline (GitHub Actions)
- [ ] Improve integration test data management
- [ ] Add performance regression tests
- [ ] Implement mutation testing for critical paths

## 8.7 Testing Best Practices (Lessons Learned)

### 8.7.1 What Worked Well
1. **TDD Approach**: Writing tests immediately after code helped catch bugs early
2. **Mock Strategy**: Mocking external services (S3, APIs) made tests fast and reliable
3. **Modular Test Files**: Separate test files per module improved organization
4. **Coverage Goals**: Setting clear targets (90%+) motivated comprehensive testing

### 8.7.2 Challenges Faced
1. **Integration Test Data**: Managing test data for S3-dependent tests was challenging
2. **Test Execution Time**: Some integration tests are slow (~33 seconds total)
3. **Team Coordination**: Ensuring everyone runs tests before committing required discipline

### 8.7.3 Recommendations for Future Iterations
1. Use fixtures for consistent test data
2. Separate fast unit tests from slow integration tests
3. Implement pre-commit hooks to run tests automatically
4. Create test data setup scripts for integration tests
5. Document test patterns and conventions in team wiki

