---
name: openclaw-project-iteration
description: OpenClaw项目迭代与记忆管理框架。当用户要求修改、完善或迭代任何OpenClaw项目（特别是金融投资分析、定时任务报告等）时，必须首先调用此Skill。它提供了"增量迭代不遗忘"的记忆管理机制、跨任务同步规则，以及CFA三级水平的专业分析标准。
---

# OpenClaw Project Iteration Framework

This skill provides a comprehensive framework for iterating on OpenClaw projects. It ensures that improvements build upon existing approved content without regression ("白改进"), maintains consistency across related tasks, and enforces deep domain expertise.

## Core Principles

1. **Incremental Iteration (增量迭代)**: Never discard the user's approved baseline (e.g., clean table formats). Add new dimensions, depth, and insights without breaking the existing structure.
2. **Global Synchronization (全局同步)**: When a data source, analysis logic, or formatting rule is updated in one task, it MUST be synchronized across all related tasks (e.g., all 11 financial reporting tasks).
3. **Deep Domain Expertise (资深专家视角)**: Act as a senior expert in the relevant field (e.g., a CFA Level 3 portfolio manager with years of experience, or a senior materials scientist for chemical stocks). Analysis must go beyond surface-level data to provide actionable, probabilistic conclusions.

## Workflow: How to Iterate on a Project

When asked to update or create an OpenClaw project, follow these steps:

### Step 1: Load the Project Memory (加载项目记忆)

Before making any changes, you MUST read the project's memory file to understand the approved baseline, formatting rules, and past iterations.

- **Action**: Read `/home/ubuntu/skills/openclaw-project-iteration/references/project_memory_{project_name}.md`
- If the file does not exist, create it based on the user's initial prompt and any provided baseline documents (e.g., PDF reports).

### Step 2: Analyze the Request against the Baseline (对比基线分析需求)

Identify exactly what needs to be added or changed.
- **Rule**: If the user says "keep the clean table format but add X", you must strictly preserve the table structure and only insert X in the appropriate place.
- **Rule**: Identify if the requested change applies to other related tasks.

### Step 3: Apply Domain Expertise Standards (应用专业标准)

Ensure the new content meets the required depth. For financial/investment projects, apply the **CFA Level 3 Portfolio Manager Standard**:

1. **Multi-Dimensional Analysis**: Do not just list technical indicators (RSI, MACD). Combine them with fundamentals (earnings reports, macro data, corporate announcements, industry news).
2. **Contextual Relevance**: Technical indicators must reflect recent news or anomalies. If a stock moves due to an earnings beat, the technical analysis must mention this catalyst.
3. **Precision**: Include exact timestamps for data (e.g., "2026-03-19 21:30:05 UTC+8") to ensure freshness.
4. **Broad Correlation (关联品种)**: When analyzing macro events, identify impacts across *all* global asset classes (Equities, Bonds, Commodities, FX, Crypto), not just the user's current holdings.
5. **Actionable Conclusions**: Every analysis must end with a concrete recommendation (Buy/Sell/Hold/Hedge), a probability assessment, and specific operational steps (e.g., "If X happens, buy Y at price Z").
6. **Arbitrage & Hedging**: Always scan for cross-market or cross-temporal arbitrage opportunities and hedging strategies.

### Step 4: Update the Content and the Memory (更新内容与记忆)

1. Generate the updated project content (e.g., the new report script or template).
2. **CRITICAL**: Update the `project_memory_{project_name}.md` file to record the new rules, formats, and logic so they are not forgotten in the next iteration.

## Specific Project Guidelines

### Financial Market Reports (11 Scheduled Tasks)

For the global financial market investment advice project (involving 11 scheduled tasks like Morning Briefing, Mid-day Report, US Pre-market, etc.), you MUST adhere to the detailed standards defined in the reference file.

- **Action**: Read `/home/ubuntu/skills/openclaw-project-iteration/references/financial_report_standards.md` for specific rules on technical indicators, macro events, asset classes (including FX, Crypto, Options, Futures), and portfolio diagnostics.

## Cross-Task Synchronization Protocol

When updating logic for one task (e.g., US Pre-market Report), you must check if the change applies to others:

1. **Shared Data Sources**: If the way you fetch or display RSI changes, update it for *all* tasks that display RSI.
2. **Shared Logic**: If you add a new asset class (e.g., FX) to the correlation analysis, ensure the Morning Briefing and Weekend Review also include it.
3. **Action**: Use the `grep` tool to find all scripts or templates related to the project and apply the update globally.
