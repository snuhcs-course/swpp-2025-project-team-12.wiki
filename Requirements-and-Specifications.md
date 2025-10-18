# 1. Document Revision History

| Version | Date | Description |
|---------|------|-------------|
| 1.0 | 2025.09.30 | initial version |
| 1.1 | 2025.10.04 | added all contents |
| 1.2 | 2025.10.18 | added explanation of recommendation feature |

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
**Given** that the user is logged in and has already set initial interests, **when* the user updates their interests during the day, **then** the system should save the new preferences immediately but apply them to personalized recommendations starting from the next day’s update.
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
## 7.1 workflow (Screen Transitions)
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
<img width="412" height="917" alt="Splash Screen" src="https://github.com/user-attachments/assets/8339acce-b029-451c-815d-da577f6c708a" />
<img width="412" height="917" alt="Sign up" src="https://github.com/user-attachments/assets/e5b7d34a-7eee-415a-afa1-918f65879a7a" />

* Automatically checks refresh token validity.  
* If valid → moves to **Home**.  
* If invalid → moves to **Sign in / up menu**.

**Failure Case Handling**
- TODO

---

### 7.2.2 Sign in / up Menu
<img width="412" height="917" alt="Sign up" src="https://github.com/user-attachments/assets/7b74f163-5487-4df7-87ce-1895e36a6f94" />
<img width="412" height="917" alt="Create profile" src="https://github.com/user-attachments/assets/07097683-65da-4550-91ee-2071e7fb5594" />
<img width="412" height="917" alt="Create profile_2" src="https://github.com/user-attachments/assets/7f2effab-0d44-413c-996a-442859c6a4a4" />
<img width="412" height="917" alt="Sign in" src="https://github.com/user-attachments/assets/08ff7885-0086-4ad7-80fe-0e983c6e3de4" />

* User selects **Sign in** or **Sign up**.  
* Provides quick access for guest mode in future extension.

**Failure Case Handling**
- TODO

---

### 7.2.3 Sign in
- Input ID and password to log in.  
- On success → move to **Home**.

**Failure Case Handling**
- Invalid ID/PW → TODO

---

### 7.2.4 Sign up → Set Interests → Set Investment Style
- Multi-step registration:  
  1. Create account (ID + password)  
  2. Choose interest tags (e.g., semiconductor, bio, finance)  
  3. Select investment style (aggressive, balanced, conservative)  
- On completion → move to **Home**.

**Failure Case Handling**
- Missing fields → TODO

---

### 7.2.5 Home (List of Stock Recommendations)
<img width="412" height="917" alt="Home_Recommendation List" src="https://github.com/user-attachments/assets/7f8066cd-0d1e-404a-8cc2-cd1a45373678" />
<img width="412" height="917" alt="Home_Recommendation List_No recommendation today" src="https://github.com/user-attachments/assets/7f353443-0847-437c-96f1-f546438687fe" />

- Default landing page after login.  
- Displays daily personalized recommendations based on user’s tags and risk style.  
- Navigation bar links to: **History**, **Index Info**, **My Profile**.  
- Pull down to refresh data.  
- Tap stock item → **Stock Recommendation Detail**.

**Failure Case Handling**
- Empty recommendation list → show “No recommendation today.”  
- Network offline → TODO

---

### 7.2.6 Stock Recommendation (Detail)
<img width="412" height="917" alt="Recommendation history" src="https://github.com/user-attachments/assets/0d6a0d15-501c-41c0-96f1-0caa34aae5cf" />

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
- News unavailable → hide news section + note “News data unavailable.”

---

### 7.2.7 Recommendation History
<img width="412" height="1926" alt="Stock" src="https://github.com/user-attachments/assets/6223dd18-5bec-4eb5-8ae4-d8a2c1581dd8" />

- Lists past recommendations chronologically.  
- Each item shows summary and recommendation date.  
- Tap item → detail view.

**Failure Case Handling**
- No history data → text “No recommendation history available.”  
- TODO

---

### 7.2.8 Index Information (KOSPI / KOSDAQ)
<img width="412" height="917" alt="Indices" src="https://github.com/user-attachments/assets/1568de2d-11ca-4886-94d7-cc860e9bcc4c" />

- Displays **KOSPI** and **KOSDAQ** indices together on a single screen.  
- Each index shows:
  - Current index value  
  - Daily change (absolute and percentage)  
  - Short textual summary  
- Tapping each index area opens a **detailed chart view** for that market.  

**Failure Case Handling**
- TODO

---

### 7.2.9 My Profile
<img width="412" height="917" alt="User profile" src="https://github.com/user-attachments/assets/e42fc68c-0e0e-4040-9e01-68ba3fc4164d" />
<img width="412" height="917" alt="Change interest" src="https://github.com/user-attachments/assets/65e8d043-03fd-425c-8225-862478d0330a" />
<img width="412" height="917" alt="change info" src="https://github.com/user-attachments/assets/d3d8bb98-b13c-4f27-aecf-de4c2bf83c1e" />
<img width="412" height="917" alt="Change PW" src="https://github.com/user-attachments/assets/0dabc106-2411-4c5d-b141-d92c4f577716" />

- Displays user information and preferences.  
- Allows:  
  - **Edit Profile → Change Password**  
  - **Re-select Interests**  
  - **Select Investment Style**  
  - **Settings → Set Notifications**  
  - **Logout**

**Failure Case Handling**
- TODO

---

### 7.2.10 Settings
<img width="412" height="917" alt="Settings" src="https://github.com/user-attachments/assets/46404bc8-58db-440a-b9c9-344511cda3f2" />
<img width="412" height="917" alt="Alarm settings" src="https://github.com/user-attachments/assets/991d0125-c165-4eb0-8b1f-85ced7882dd0" />

- Manage daily notification options and account preferences.  
- Delete account → confirmation popup before execution.

**Failure Case Handling**
- Notification permission denied → Request notification permission  
