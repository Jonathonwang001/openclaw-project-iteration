# Project Memory: US Stock & Global Financial Market Reports (11 Tasks)

## 1. Project Overview
- **Description**: Comprehensive global financial market investment advice system with 11 scheduled daily/weekly reports
- **Goal**: Provide senior portfolio manager-level analysis (CFA Level 3 equivalent) with actionable trading recommendations
- **Related Tasks**: 
  1. Early Morning Alert (06:30)
  2. Market Anomaly Alert (08:00)
  3. Industry News Tracking (09:00)
  4. Mid-day Report (11:30)
  5. Individual Stock Monitoring Update (12:00)
  6. Hot Sector Tracking (14:00)
  7. A-Share Close Summary (15:00)
  8. HK Stock Close Report (16:00)
  9. Evening Information (20:30)
  10. US Pre-market Report (21:00)
  11. Weekend Review & Technical Analysis (Saturday 09:00)

## 2. Approved Baseline (Do Not Regress)

### Format & Structure
- **Clean Markdown Tables**: All data must be presented in well-structured Markdown tables, not plain text lists
- **Data Timestamps**: Every section must include precise timestamps (e.g., `数据时间：2026-03-19 21:30:05 UTC+8`) to prove data freshness
- **Email Format**: HTML format sent to jonathonwang@foxmail.com via SMTP

### Existing Sections (From US Pre-market Report 2026-03-19 21:30)
1. **Major Events** (重大事件): Geopolitics, Macro Economics, Industry Dynamics
2. **Classification Analysis** (分类分析): Major Event Probability Judgment, Market Sentiment Deep Analysis, Complete Decision Table by Asset Class, Portfolio Diagnostics
3. **Risk Alerts** (风险提示): Risk type, probability, impact, triggers, response strategies
4. **Follow-up Time Points** (后续关注时间点): Important upcoming events
5. **Report Summary** (报告总结): Core viewpoints and comprehensive operation suggestions

## 3. User Feedback & Required Enhancements (From Latest Iteration)

### Technical Indicators Enhancement
- **Current Issue**: Technical indicators (RSI, MACD) are listed separately without context
- **Required Fix**: Combine technical indicators into a single "Technical & Fundamental Analysis" column
- **Rule**: Technical movements MUST be explained by recent news, earnings, macro data, or corporate announcements
- **Example**: "RSI 75 (Overbought) driven by Q3 earnings beat and new AI chip announcement, not just momentum"

### Major Events & Correlation
- **Current Issue**: Correlated assets limited to user's current holdings
- **Required Fix**: Expand to ALL global asset classes
- **Asset Classes to Include**:
  - Equities: US (SPY, QQQ, individual stocks), A-Shares, HK, Europe
  - Commodities: Oil (USO), Gold (GLD, IAU), Copper, etc.
  - Forex: USD/CNY (Onshore/Offshore), USD/GBP, USD/CHF, USD/JPY, USD/HKD, USD Index (DXY)
  - Crypto: BTC, ETH, USDC issuers (CRCL)
  - Derivatives: Options, Futures

### Actionable Conclusions
- **Current Issue**: Analysis provided without clear recommendations or operational steps
- **Required Fix**: Every analysis must conclude with:
  1. Concrete recommendation (Buy/Sell/Hold/Hedge)
  2. Probability assessment (e.g., 60% probability)
  3. Specific operational steps (e.g., "If CPI > 3%, short SPY and buy GLD at $450")

### Asset Class Specificity
- **Tech/Growth**: Do not just list ETFs (QQQ). Identify specific high-conviction stocks based on news
  - Example: If news mentions compute power shortage, list NVDA as a key holding
- **Crypto**: Always include BTC, ETH, and relevant equities (CRCL as USDC issuer)
- **Forex**: Dedicated section with major pairs (CNY, GBP, CHF, JPY, HKD) vs USD, plus DXY
- **Options & Futures**: Include relevant derivatives for hedging and arbitrage analysis

### Portfolio Diagnostics (主人持仓诊断)
- **Current Issue**: Only US holdings analyzed; missing A-Shares and HK holdings
- **Required Fix**: Include all markets (US, A-Shares, HK, Crypto)
- **Analysis Depth**: Combine technical indicators with company/industry fundamentals and recent announcements
- **Verdict**: Synthesized recommendation (Hold, Add, Trim, Close) based on combined analysis

### Arbitrage & Hedging
- **New Requirement**: Actively scan for:
  1. Cross-market arbitrage (A-share vs HK-share premium)
  2. Cross-temporal arbitrage (Futures vs Spot)
  3. Hedging strategies using Options or Futures

## 4. Domain Expertise Requirements
- **Role**: Senior portfolio manager with CFA Level 3 certification and 10+ years experience
- **Sub-specialties**: Materials science, chemicals, semiconductors, energy, fintech, healthcare
- **Key Focus Areas**: 
  - Multi-dimensional analysis (technicals + fundamentals + macro + micro)
  - Cross-market correlation and arbitrage
  - Probability-weighted decision making
  - Risk-adjusted position sizing

## 5. Cross-Task Synchronization Rules
When updating any of the 11 tasks, apply these rules globally:
1. **Shared Data Sources**: If RSI calculation or display changes, update all 11 tasks
2. **Shared Logic**: If adding Forex analysis, ensure all 11 tasks include it
3. **Shared Asset Classes**: If adding Options/Futures, include in all relevant tasks
4. **Timestamp Precision**: All tasks must use precise timestamps (to the second)

## 6. Implementation Checklist for Next Iteration
- [ ] Rewrite technical indicators section to combine with fundamentals
- [ ] Expand correlated assets to all global asset classes
- [ ] Add probability and actionable conclusions to all analyses
- [ ] Include specific stock recommendations (not just ETFs)
- [ ] Add dedicated Forex section with major pairs
- [ ] Include Options and Futures analysis
- [ ] Expand portfolio diagnostics to all markets (US, A-Shares, HK, Crypto)
- [ ] Add arbitrage and hedging opportunity scanning
- [ ] Validate cross-task synchronization across all 11 reports
