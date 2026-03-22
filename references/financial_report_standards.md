# Financial Report Standards (OpenClaw)

This document defines the strict standards for generating and iterating on the 11 scheduled financial market reports in OpenClaw.

## 1. Baseline Formatting
- **Clean Tables**: Always use clean, well-structured Markdown tables for data presentation. Do not revert to plain text lists.
- **Data Timestamps**: Every section or data point must include a precise timestamp (e.g., `数据时间：2026-03-19 21:30:05 UTC+8`). This proves the data is fresh, not just when the script ran.

## 2. Technical Indicators & Fundamentals Integration
- **Do NOT** just list RSI, MACD, etc., in separate columns without context.
- **DO** combine technical indicators into a single "Technical & Fundamental Analysis" column or section.
- **Requirement**: Technical movements must be explained using recent news, corporate announcements, earnings reports (annual/semi-annual), or macro/micro data.
  - *Example*: "RSI is 75 (Overbought). This is driven by the recent Q3 earnings beat and the announcement of a new AI chip, rather than pure market momentum."

## 3. Macro Events & Broad Correlation (重大事件与关联品种)
- **Probability & Impact**: Every major event must include a probability assessment (e.g., 60%) and a clear impact direction (Bullish/Bearish/Neutral).
- **Global Asset Correlation**: Do not limit correlated assets to the user's current portfolio. You must scan and list impacts across all global financial instruments:
  - Equities (US, A-Shares, HK, Europe)
  - Commodities (Oil, Gold, Copper, etc.)
  - Forex (USD Index, USD/CNY (Onshore/Offshore), GBP/USD, USD/CHF, USD/JPY, HKD)
  - Crypto (BTC, ETH, USDC issuers like CRCL)
  - Derivatives (Options, Futures)

## 4. Actionable Conclusions & Arbitrage
- **No Empty Analysis**: Every analysis (whether fund flows, macro events, or technicals) must conclude with a specific recommendation.
- **Operational Steps**: State exactly what to do (e.g., "If CPI > 3%, short SPY and buy GLD").
- **Arbitrage Opportunities**: Actively look for and report risk-free arbitrage opportunities across markets (e.g., A-share vs HK-share premium) or across time (Futures vs Spot).
- **Hedging**: Suggest hedging strategies using Options or Futures when appropriate.

## 5. Portfolio Diagnostics (主人持仓诊断)
- **Comprehensive Coverage**: Include holdings across all markets (US, A-Shares, HK, Crypto).
- **Deep Analysis**: Combine technical indicators with company/industry fundamentals and recent announcements.
- **Clear Verdict**: Provide a synthesized recommendation (Hold, Add, Trim, Close) based on the combined analysis.

## 6. Specific Asset Class Requirements
- **Tech/Growth**: Do not just list ETFs (like QQQ). Identify specific high-conviction stocks based on the news (e.g., if compute power is in the news, list NVDA).
- **Crypto**: Always include major coins (BTC, ETH) and relevant equities (e.g., CRCL as a USDC issuer).
- **Forex**: Always include a dedicated section or columns for major currency pairs against the USD (CNY, GBP, CHF, JPY, HKD) and the Dollar Index (DXY).

## 7. Cross-Task Synchronization
If you update the logic for one report (e.g., adding exact timestamps to the US Pre-market report), you MUST apply the same logic to the other 10 reports (Morning Briefing, Mid-day, A-Share Close, HK Close, Weekend Review, etc.).
