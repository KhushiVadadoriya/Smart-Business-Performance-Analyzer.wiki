# Analysis Engines Overview

The Smart Business Performance Analyzer relies on discrete versions of its data processing pipeline. By maintaining explicit versions of the engine, the system ensures that old assumptions aren't broken by new features, making the mathematical insights reliable and testable.

## Version 1: The Original Analysis Pipeline
_Located heavily in `app/api/v1/analyze.py` and `app/api/v1/insights.py`_

**V1** laid the foundation for processing datasets. It was strictly focused on univariate Time-Series analysis.
* **Logic**: It assumes that every dataset contains a `date` column and multiple target metrics. 
* **Capabilities**: 
  - Standardizing dates across the dataset.
  - Generating static charts like correlation heatmaps (via V1 `insights.py`).
  - Providing a high-level summary of exactly the data passed in without advanced business inference.

## Version 3: The Intelligent Pipeline (Current Active Version)
_Located heavily in `app/api/v3/` and `app/services/` (`analysis_engine_v3.py`, `snapshot_engine_v3.py`)_

Version 3 significantly scales the power of the analytics by introducing **Snapshot Data** and **Top Movers**. Unlike V1, V3 is dynamically aware of the structure of the incoming data context.

### The Time-Series Engine (`analysis_engine_v3.py`)
When the user provides a `date` column, V3 activates the Time-Series engine. 
* **Goal**: Understand trends over time.
* **Logic**: 
  1. Aggregates data daily, monthly, or yearly.
  2. Compares strictly the 'Current Period' vs the 'Previous Period' (e.g., this month vs last month) to calculate Growth Rates and absolute changes.
  3. Prepares Recharts-friendly JSON arrays so the frontend can immediately render Multi-Metric Bar Charts and Line Charts.

### The Snapshot Engine (`snapshot_engine_v3.py`)
If business data isn't a timeline (e.g., Q1 Performance across 100 Employees), it acts as a **Snapshot**. If a user selects an `Entity Column` instead of a date column during Step 3, the Snapshot engine takes over.
* **Goal**: Rank and compare discrete entities (e.g., regions, products, employees).
* **Logic**:
  1. Groups all data by the chosen entity.
  2. Identifies the **Top Movers** — the entities contributing the most to a target metric.
  3. Formats the data for Pie Charts and Top Mover grids, shifting the insights from "when did this happen?" to "who or what is responsible for this?"

### Generating Automated Insights
In both V3 engines, rules are hardcoded to generate natural-language strings (e.g., `"Sales grew by +15% this period, but Cost also rose."`). These strings are instantly pushed to the frontend, requiring zero mapping logic on the client side.
