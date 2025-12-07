# 1. Document Revision History

| Version | Date | Description |
|---------|------|-------------|
| 1.0 | 2025.09.30 | initial version |
| 1.1 | 2025.10.04 | added all contents |
| 1.2 | 2025.10.18 | added explanation of recommendation feature |
| 1.3 | 2025.11.02 | updated Figma Wireframe to Ver 2 |
| 1.4 | 2025.11.16 | updated Figma Wireframe to Ver 2.2 |

# 2. Project Abstract
Recently, public interest in stock investing has surged, creating an environment where anyone can easily participate in the market. However, individual investors face a major challenge: it is extremely difficult to filter and interpret the overwhelming flow of information—from countless news articles and complex financial statements to volatile stock price data. This information asymmetry and the high barrier to analysis often prevent individuals from making sound investment decisions.

This project aims to address that challenge by leveraging Large Language Model (LLM) technology. By automatically analyzing massive datasets, we will build a summarization system that delivers clear, AI-driven insights every morning before the market opens. This system will save users significant time and effort while enabling them to make more informed judgments based on objective, systematically analyzed data.

The importance of this project lies in lowering the entry barrier to the complex stock market. By providing reliable and easy-to-understand AI analysis, it empowers a broader range of people to engage in thoughtful and responsible investing.

# 3. Customer
Our primary customers are individual investors who are interested in stock trading but find it difficult to analyze daily market information. More specifically, this includes:
- Individuals overwhelmed by the vast amount of market news and data but unsure which information truly matters
- Those who want to quickly understand complex financial statements and company information
- Investors who value having objective, structured analysis delivered before the market opens to guide their daily decision-making

# 4. Competitive Landscape
<img alt="그림1" src="https://github.com/user-attachments/assets/c1a436e6-dc8f-4844-a1c0-75ddbfbfb919" />

Compared to other financial analysis services, Daily Insight offers a uniquely integrated and LLM–based approach that simplifies how users understand the market. While platforms like Seeking Alpha provide strong insights, they require high effort and financial knowledge, and Toss Securities or Moneytoring often deliver useful data but with limited depth or moderate difficulty. This leaves many investors jumping between tools to gather fundamentals, technical indicators, news updates, and broader market context.

Daily Insight resolves these issues by unifying comprehensive daily stock reports, multi-source analytics, and real-time KOSPI, KOSDAQ, and overall market sentiment into one easy, accessible experience. LLM transforms complex data into clear, actionable insights without overwhelming the user. By combining breadth with simplicity, Daily Insight positions itself not just as a recommendation tool but as a practical daily companion for smarter, more confident investment decisions.

# 5. Functional Requirements
## 5.1 User Stories
### 5.1.1 List of Stock Analysis Summaries
* User Story  
  As an investor, I want to read summaries for the analysis of all stocks enlisted in the Korean Stock Market, with the analysis consisting of fundamental, technical, and news-based analysis, so that I can choose which stock I want to read the analysis of, in depth.
* Acceptance Criteria  
  **Given** The user did not apply any list filters  
  **When** the user opens the first tab  
  **Then** the app should display a list of summaries, ordered by market cap size.

### 5.1.2 Filtering the List of Stock Analysis Summaries
* User Story  
  As an investor, I want to filter the list of stock analysis summaries, so that I can view only the stocks that match my current focus
* Acceptance Criteria  
  **When** the user filters by the "industry" filter or the "size" filter  
  **Then** the app filters the summaries list appropriately.

### 5.1.3 Detailed Stock Analysis and Stock Information
* User Story  
  As an investor, I want to read the summarized, fundamental, technical, and news-based analysis of each stock, as well as the stock information and corporate information, so that it can aid in my understanding of the state of the stock.
* Acceptance Criteria  
  **Given** the user is interested in a particular stock,  
  **When** the user selects that stock from the summaries list  
  **Then** the app should display fundamental analysis, technical analysis, and related news of that stock, as well as the stock's ticker, current price, price change amount/percent, graph of price change, corporate overview, size, value, profitability, and dividends.

### 5.1.4 Market Analysis
* User Story  
  As an investor, I want to read summaries for the analysis of the whole Korean Stock Market, so that I can minimize the effort of searching for the info myself.
* Acceptance Criteria  
  **When** the user opens the second tab  
  **Then** the system should display 3 types of korean market analysis summaries, ordered as: General, KOSPI, KOSDAQ.  
  <br>
  **When** the user clicks on a market index,  
  **Then** the system should display the current price, price change amount & percent, price change graph, and market conditions of that market index.

### 5.1.5 Stocks Watchlist
* User Story  
  As an investor, I want to modify my stock interests, so that I can filter the summaries list to show only the stocks that match my current focus.
* Acceptance Criteria  
  **Given** that the user is logged in and has already set interests  
  **When** the user updates their interests  
  **Then** the system should save the new preferences immediately.  
  <br>
  **Given** that the user is logged in and has already set interests  
  **When** the user clicks the "watchlist" filter in the first tab
  **Then** the app filters the summaries list to only show the stocks in the user's watchlist immediately.

### 5.1.6 User Profile
* User Story  
  As a signed in user, I want to modify my nickname and change my password, logout, and delete account, so that I can control my profile state.
* Acceptance Criteria  
  **Given** that the user is logged in  
  **When** the user clicks the third tab  
  **Then** the app should display buttons for: nickname modification, password modification, logout, and account delete.

### 5.1.7 Guest Access
* User Story  
  As a casual user who does not want to create an account, I want to access the app without logging in, so that I can conveniently check today’s insights without sharing personal information.
* Acceptance Criteria  
  **Given** that the user is not logged in  
  **When** the user opens the app  
  **Then** the app should allow the user to opt in to a no-login process.

# 6. Non-functional Requirements:
| | Requirement    | Description |
|-| ---------------|-------------|
|1| Briefing Latency | Since data are pre-collected every morning through scheduled web crawling and saved in S3 storage, real-time briefing does not require significant computation time. We implemented shared memory store system so that the system can respond within 1 seconds per request (with pickle, byte transform for faster response) |
|2| Safety | The application uses JWT tokens stored in cookies. To prevent replay attacks, a refresh token mechanism is implemented. And, applying django's CSRF token also. | 
|3| Privacy | We collect only minimal user information, including basic profiles and portfolios. User data is isolated, ensuring that no account can access or view another user's activity or preferences. | 
|4| Deployment | The application is deployed manually on AWS EC2 instances. Deployment versions are managed directly by the development team without CI/CD automation to ensure controlled and stable releases. | 
|5| Infinite Scroll | The application shows stock list with infinite scroll in order of market capitalization. So users can check important stocks easily and see many stocks smoothly. |


# 7. User Interface Requirements
## 7.1 Wireframe & UI Concept
* Wireframe (Figma, ver2.2, 2025-11-16)<br>https://www.figma.com/design/qR5HAbPgTrb86ZF6VRYrDv/Daily-Insight?node-id=449-1284&p=f&t=X87UXicYqUlbLjOD-0
* Wireframe (Figma, ver2.1, 2025-10-6)<br>https://www.figma.com/design/qR5HAbPgTrb86ZF6VRYrDv/Daily-Insight?node-id=362-1957&p=f&t=mFJqcjNtjxRn3osW-0
* Wireframe (Figma, ver1, 2025-09-30)<br>https://www.figma.com/design/qR5HAbPgTrb86ZF6VRYrDv/Daily-Insight?node-id=0-1&t=lYIyDc2YpFwKbLIk-1
### 7.1.1 Color Palette
Ver 1 (Concept: Ocean Blue)
* Primary: #50CAFF <br>
* Secondary: #5DE7FF <br>
* Tertiary: #93FFFF <br>
* Background: #EEF2F3 <br>
* Text: Black #000000, Red #F40000, Blue #0019F4 <br>

Ver 2 (Concept: Modern Black & White)
* Primary: #2C2C2C Light Black <br>
* Secondary: #000000 Black <br>
* Tertiary: #F5F5F5 Grey <br>
* Background: #FFFFFF White <br>
* Text: Black #000000, Red #E0144C, Blue #2563EB <br>

Ver 2.2 (latest)  
<img width="549" height="817" alt="image" src="https://github.com/user-attachments/assets/473f55d7-03c3-4e83-af81-f08d3d87c111" />

## 7.1.2 workflow (Screen Transitions)
The screen flow of Daily Insight proceeds as follows:
<img style="width: 100px; height: auto;" alt="Data Flow Diagram Whiteboard in Dark Yellow Light Yellow Black Monochromatic Style (5)" src="https://github.com/user-attachments/assets/d078be80-e3da-458b-9e93-49ad31f57420" />


1. **Start App**
    - If a **valid refresh token** exists → move directly to **Home (List of Stock Analysis)**.
    - If the token is **invalid or absent** → go to **Sign in / up menu**.

2. **Sign in / up menu**
    - User can choose either **Sign in** or **Sign up**.
    - After successful login/sign-up → move to **Home**.

3. **Home (List of Stock Analysis)**
    - Displays daily stock analyses
    - Navigation bar allows transitions to:
        - **Index Information (KOSPI / KOSDAQ)**
        - **My Profile**
    - Selecting a stock item → opens **Stock Detail** page.

4. **Stock Detail**
    - Shows reasoning, related news, and financial information.
    - **Return button** → back to **Home**.

5. **Index Information**
    - Shows the market index of KOSPI/KOSDAQ and analyses of those

6. **My Profile**
    - Allows access to:
        - **Change Name**
        - **Change Password**
        - **withdraw**
    - **Logout** → return to **Sign in / up menu**.

7. **Failure and Exceptional Cases**
    - **Invalid token** → redirected to **Sign in / up menu**.
    - **Network timeout or API failure** → show error toast with “Retry” option.
    - **LLM reasoning unavailable** → display cached data with a “Partial Analysis” notice.

## 7.2 views

---

### 7.2.1 Splash / Start App
<img width="206" alt="image" src="https://github.com/user-attachments/assets/b5d9162d-82fb-4b63-b772-6b15f3cc7973" />


* Automatically checks refresh token validity.
* If valid → moves to **Home**.
* If invalid → moves to **Sign in / up menu**.

**Failure Case Handling**
- Invalid or expired token (TOKEN_INVALID, TOKEN_EXPIRED) → Redirect to Sign in / up screen with toast message.
- Snapshot not found or network timeout (SNAPSHOT_404, NETWORK_TIMEOUT) → Proceed to Home screen in “pending” mode with top error banner and Retry button.

---

### 7.2.2 Sign in / up Menu
<img width="206" alt="image" src="https://github.com/user-attachments/assets/c2281237-1c6d-4fcb-a184-c5cc32a53765" />

* User selects **Sign in** or **Sign up**.
* Provides quick access for guest mode in future extension.

**Failure Case Handling**
- Network failure → Inline error message (NETWORK_ERROR_SIGNIN) and Retry option.
- Server 4xx/5xx errors → Temporary service banner + “Contact Support” link.

---

### 7.2.3 Sign in
<img width="206" alt="image" src="https://github.com/user-attachments/assets/e58901a3-9d8d-49f8-bce8-0b43eb28b703" />

- Input ID and password to log in.
- On success → move to **Home**.

**Failure Case Handling**
- Invalid credentials (INVALID_CREDENTIALS) → Warning text under input field; show CAPTCHA after 3 failed attempts.
- Server error (AUTH_5XX) → Top error banner and Retry option.
- Rate limit exceeded (RATE_LIMIT) → Display remaining cooldown seconds before next attempt.

---

### 7.2.4 Sign up
<img width="206" alt="image" src="https://github.com/user-attachments/assets/7d138e56-d6d8-48c1-8b5e-0e0c5cb2c09b" />

- Create account (ID + password)
- On completion → move to **Home**.

**Failure Case Handling**
- Missing required fields (FORM_MISSING) → Highlight the missing field and show inline notice.
- Duplicate ID or conflict (DUP_USER) → Error text under ID input field.
- Network timeout → Temporarily save progress and show “Please retry” prompt.

---

### 7.2.5 Home
<img width="206" alt="image" src="https://github.com/user-attachments/assets/fbea60df-f219-4133-ae0e-1e78c9e76f4e" />

- Default landing page after login.
- Displays daily stock analysis.
- Navigation bar links to: **Index Info**, **My Profile**.
- Pull down to refresh data.
- Tap stock item → **Stock Detail**.

**Failure Case Handling**
- Empty list → show "No analysis available today."
- Offline mode → Show offline banner and, if available, last cached list.
- Outdated snapshot → Show "Last updated: YYYY-MM-DD HH:mm" timestamp banner.

---

### 7.2.6 Stock Detail
<img width="206" alt="image" src="https://github.com/user-attachments/assets/e0397f4f-1e10-4971-8de7-5c251f21b86f" />

- Displays detailed information for a selected stock.
- The view contains multiple sections:
    - **Stock header**: stock name, current price, and daily change (%)
    - **Price chart**: line graph with selectable periods (1W / 1M / 3M / 6M / 1Y)
    - **Market summary**: shows recent quarterly and annual performance data
    - **Valuation metrics**: PE Ratio, Price to Book Value, Price to Cashflow, etc.
    - **Dividend information**: payout ratio, yield, and latest ex-dividend date

**User Interaction**
- Selecting a stock from the Home screen opens this view.
- The period selector (1W / 1M / 3M / 6M / 1Y) dynamically updates the chart.
- Scrolling reveals more financial details below the chart.
- The back arrow button returns to the Home screen.

**Failure Case Handling**
- Missing news data (NEWS_EMPTY) → Hide news section and display "News data unavailable."
- Metrics load failure (METRIC_TIMEOUT) → Show metric skeleton view and message "Try again later."
- Incomplete chart data → Restrict selectable periods to available data range.

---

### 7.2.7 Index Information (KOSPI / KOSDAQ)
<img width="206" alt="image" src="https://github.com/user-attachments/assets/84196ae2-a0db-4c4e-b998-9934096c0ef9" />
<img width="206" alt="image" src="https://github.com/user-attachments/assets/ea8b8a2e-b096-4d9c-be4b-bee18a7a419b" />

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

### 7.2.8 My Profile
<img width="206" alt="Android Compact - 11" src="https://github.com/user-attachments/assets/55ff0f2c-06fb-48c7-b366-3c6c6cf1ccb3" />
<img width="206" alt="Android Compact - 13" src="https://github.com/user-attachments/assets/b3e9cce2-ebdc-4ad3-909d-878ea28a8adb" />
<img width="206" alt="image" src="https://github.com/user-attachments/assets/ad41c435-23cc-4581-b31f-6572aa03d354" />
<img width="206" alt="image" src="https://github.com/user-attachments/assets/36c22429-b3b4-4be0-88ca-c9437e55d86c" />

- Displays user information.
- Allows:
    - **Change Name**
    - **Change Password**
    - **Withdraw** (account deletion)
    - **Logout**

**Failure Case Handling**
- Save failure (PROFILE_SAVE_FAIL) → Roll back unsaved changes and show error banner.
- Permission or session error → Prompt user to re-login via toast message and link.
- Account deletion failure → Display "Deletion failed, please try again later" message and offer Retry or Contact Support options.