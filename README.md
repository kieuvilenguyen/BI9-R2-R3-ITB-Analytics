<div align="center">

# Corporate BI & Growth Simulation
### ITB Commercial Performance & Strategic Analytics

*End-to-End Business Intelligence · Star Schema Modeling · Financial Simulation*
*BI9 Competition — Rounds 2 & 3*

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=flat-square&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e?style=flat-square)](LICENSE)
[![Competition](https://img.shields.io/badge/BI9%20Competition-Rounds%202%20%26%203-6366f1?style=flat-square)]()

</div>

---

## Table of Contents

1. [Business Problem & Context](#1-business-problem--context)
2. [Analytical Framework & Technology Stack](#2-analytical-framework--technology-stack)
3. [Quick Start](#3-quick-start)
4. [Data Engineering & ETL Pipeline](#4-data-engineering--etl-pipeline)
5. [Diagnostic Analytics](#5-diagnostic-analytics)
6. [Customer Value Segmentation (RFM)](#6-customer-value-segmentation-rfm)
7. [Star Schema Data Warehouse](#7-star-schema-data-warehouse)
8. [Power BI Dashboard](#8-power-bi-dashboard)
9. [Strategic Financial Simulations](#9-strategic-financial-simulations)
10. [Strategic Recommendations](#10-strategic-recommendations)
11. [Repository Structure](#11-repository-structure)

---

## 1. Business Problem & Context

**ITB** is a Vietnamese commercial distributor operating across multiple consumer product lines. Despite consistent top-line revenue growth, the executive board identified a structural performance anomaly: revenue expansion was accompanied by **customer base contraction** — indicative of increasing average transaction value from a shrinking, non-recurring customer pool rather than genuine growth.

ITB's historical acquisition model relied on low-margin **Products A & B** as customer entry points, with the expectation that acquired customers would subsequently upgrade to the premium **Product C**. This project audits the empirical validity of that model and develops forward-looking financial recommendations.

**Analytical Objectives:**

1. Evaluate the conversion efficiency of the A/B → C funnel using longitudinal cohort data.
2. Quantify customer retention through quarterly cohort analysis and 90-day churn measurement.
3. Construct a normalized Star Schema Data Warehouse for BI tool ingestion.
4. Model 2025 Website cost re-structuring (BEP) and 2026 strategic capital reallocation scenarios.

> 📄 Official competition prompts: [Round 02 Requirements](docs/bi9-round2-requirements.pdf) | [Round 03 Requirements](docs/bi9-round3-requirements.pdf)

---

## 2. Analytical Framework & Technology Stack

**Pipeline:**

```
Raw Transactions (5 parts) → ETL & Cleaning → Diagnostic Analytics → Star Schema Modeling → Financial Simulations
```

| Layer | Notebook | Scope |
| :--- | :--- | :--- |
| Data Engineering | [`01_etl_data_pipeline.ipynb`](notebooks/01_etl_data_pipeline.ipynb) | Ingestion, cleaning, master dataset export |
| Diagnostic Analytics | [`02_diagnostic_business_analytics.ipynb`](notebooks/02_diagnostic_business_analytics.ipynb) | Funnel, retention, RFM, channel profitability |
| Schema Modeling | [`03_star_schema_data_modeling.ipynb`](notebooks/03_star_schema_data_modeling.ipynb) | Star Schema construction & CSV export |
| Financial Modeling | [`04_strategic_financial_simulations.ipynb`](notebooks/04_strategic_financial_simulations.ipynb) | BEP (2025), scenario simulations (2026) |

**Stack:** Python (`pandas`, `numpy`, `matplotlib`, `seaborn`) · Power BI · VS Code (Jupyter Extension)

---

## 3. Quick Start

### Prerequisites

- Python 3.10+
- Jupyter Notebook or VS Code with the Jupyter extension

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/kieuvilenguyen/corporate-bi-growth-simulation.git
cd corporate-bi-growth-simulation

# 2. Create and activate a virtual environment (recommended)
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt
```

### Data Setup

Raw data files are excluded from Git due to size constraints. Place the source CSV files into `data/raw/` before running the notebooks:

```
data/raw/
├── dim_customer.csv
├── dim_product.csv
├── dim_stores.csv
├── dim_order_part_1.csv
├── dim_order_part_2.csv
├── dim_order_part_3.csv
├── dim_order_part_4.csv
└── dim_order_part_5.csv
```

### Run

Execute the notebooks in numbered order from the `notebooks/` directory:

```
01 → 02 → 03 → 04
```

Each notebook resolves file paths dynamically and supports execution from either the project root or the `notebooks/` subfolder.

---

## 4. Data Engineering & ETL Pipeline

**Source:** 2,107,643 raw transaction records across 5 partitioned CSV files. [`01_etl_data_pipeline.ipynb`](notebooks/01_etl_data_pipeline.ipynb) produces a clean analytical master dataset of **2,049,263 records** (2022–2024) through the following operations:

1. **Type parsing:** `order_date` and `dob` converted to `datetime64[ns]`.
2. **Categorical normalization:** Redundant education labels consolidated; missing categorical values imputed as `Unknown`.
3. **Referential integrity enforcement:** 56,435 orphan transaction records (referencing non-existent customer IDs) removed.
4. **Temporal scope filter:** Year 2021 excluded — single-day coverage would bias YoY trend analysis.

---

## 5. Diagnostic Analytics

### 5.1. Revenue vs. Customer Base Divergence

Revenue grew 21.2% from 2022 to 2024 while the active customer base contracted 10.6% in 2023, confirming that top-line growth was driven by higher average transaction value rather than customer base expansion.

| Year | Revenue (VND) | Gross Profit (VND) | Active Customers | Customer YoY Δ |
| :---: | :---: | :---: | :---: | :---: |
| 2022 | 7,213,973,112,382 | 698,891,680,305 | 406,738 | Baseline |
| 2023 | 7,097,189,459,768 | 782,153,968,986 | 363,732 | −10.57% |
| 2024 | 8,746,644,109,265 | 760,291,970,111 | 383,421 | +5.41% |

### 5.2. Loss-Leader Funnel Conversion

New customer acquisition via Products A & B declined 59% over the period, while the A/B → C conversion rate collapsed from **13.30% (2022)** to **2.56% (2024)**, indicating concurrent top-of-funnel shrinkage and mid-funnel leakage.

<p align="center">
  <img src="assets/charts/bait_funnel_conversion.png" width="85%" alt="A/B Funnel Conversion Chart" />
</p>
<p align="center"><i>Figure 1: A/B acquisition volume and A/B → C conversion rate trend (2022–2024)</i></p>

### 5.3. Customer Retention

Overall 90-day churn rate: **85.01%**. Cohort analysis confirms 86%–91% of customers do not return after their first purchase quarter, across all acquisition cohorts.

<p align="center">
  <img src="assets/charts/cohort_retention_heatmap.png" width="95%" alt="Cohort Retention Heatmap" />
</p>
<p align="center"><i>Figure 2: Quarterly cohort retention heatmap (2022–2024)</i></p>

---

## 6. Customer Value Segmentation (RFM)

Customers segmented by Product C purchase history. Product C buyers exhibit significantly superior RFM metrics across all three dimensions:

| RFM Dimension | Product C Buyers | Others | Ratio |
| :---: | :---: | :---: | :---: |
| Recency (days) | 314.6 | 469.8 | −33% |
| Frequency (orders) | 3.33 | 1.93 | +73% |
| Monetary (VND) | 90,530,016 | 17,063,374 | +430% |

<p align="center">
  <img src="assets/charts/rfm_comparison.png" width="100%" alt="RFM Comparison Chart" />
</p>
<p align="center"><i>Figure 3: RFM comparison — Product C buyers vs. non-C buyers</i></p>

---

## 7. Star Schema Data Warehouse

[`03_star_schema_data_modeling.ipynb`](notebooks/03_star_schema_data_modeling.ipynb) transforms the flat master dataset into a Star Schema comprising **1 Fact table** and **6 Dimension tables**, exported to `data/processed/` as UTF-8-BOM CSVs.

```
             [dim_customer]        [dim_product]
            (customer_key)          (product_key)
                   │                     │
                   └──► [fact_order] ◄───┘
                   ┌──►   (Central)  ◄───┐
                   │                     │
             [dim_stores]          [dim_channel]
             (store_key)           (channel_key)
                   │                     │
                   ▼                     ▼
              [dim_date]      [dim_order_status]
              (date_key)      (order_status_key)
```

Surrogate keys replace natural business keys throughout. Online transactions retain `NULL` `store_key` by design. See [`data_dictionary.md`](data_dictionary.md) for full schema specification.

---

## 8. Power BI Dashboard

An interactive executive dashboard monitors core KPIs: revenue, net profit, channel margins, and product mix.

![ITB Executive Dashboard](assets/dashboards/dashboard_preview.png)

### Channel Profitability Analysis

Physical channels (Stores, Premium) bear a shared retail headcount cost of 838.6 B VND/year, compressing net profit margins to 48.8%–58.1%. Digital channels (Website: **95.4%**, Ecommerce: **73.3%**) operate with substantially lower cost structures.

<p align="center">
  <img src="assets/charts/channel_performance_margin.png" width="85%" alt="Channel Performance Margin Chart" />
</p>
<p align="center"><i>Figure 4: Net profit margin by channel (2022–2024)</i></p>

---

## 9. Strategic Financial Simulations

### 9.1. Website BEP Analysis (2025)

Under the 2025 cost structure (Fixed: 20.7 B VND/year; Variable: payment gateway 2%, shipping, email acquisition cost):

| Metric | Value |
| :--- | :--- |
| Avg. Contribution Margin / Order | 10,648,159 VND |
| Break-even Volume | 1,944 orders/year |
| 2024 Actual Website Volume | 186,342 orders/year |

Setting a 130% BEP ceiling as a growth target would constrain Website volume to 2,527 orders — a **−98.6% reduction** from 2024 actuals — producing a **−25.61% corporate revenue contraction**.

<p align="center">
  <img src="assets/charts/revenue_projection_130_bep.png" width="75%" alt="Revenue Projection at 130% BEP" />
</p>
<p align="center"><i>Figure 5: Corporate revenue impact if Website is constrained to 130% BEP (2025)</i></p>

### 9.2. Strategy A+ Scenario Simulations (2026)

Strategy A+ models the financial impact of phasing out Product B, rationalizing physical store footprint, renegotiating partner commissions, and reinvesting freed capital into Website digital marketing.

| Scenario | 2026 Net Profit | YoY Change |
| :--- | :---: | :---: |
| 2024 Baseline | 6,101 B VND | — |
| A+ Base Case (ROAS 5:1) | 6,519 B VND | **+6.85%** |
| A+ Optimistic Case (ROAS 6:1) | 6,793 B VND | **+11.34%** |

<p align="center">
  <img src="assets/charts/strategy_aplus_comparison.png" width="80%" alt="Strategy A+ Scenario Comparison" />
</p>
<p align="center"><i>Figure 6: 2026 projected net profit under Strategy A+ scenarios</i></p>

---

## 10. Strategic Recommendations

1. **Discontinue the loss-leader acquisition model.** Product B should be phased out; Product A transitioned to a self-sustaining margin contributor rather than an acquisition subsidy.
2. **Reallocate capital from physical to digital channels.** Redirect store fixed-cost savings into Website marketing to leverage the channel's 95%+ net profit margin.
3. **Implement a Product C-focused CRM program.** Direct retention investment toward the high-LTV Product C segment to reduce structural churn.

---

## 11. Repository Structure

```
corporate-bi-growth-simulation/
├── assets/
│   ├── charts/                  # Exported matplotlib / seaborn figures
│   └── dashboards/              # Power BI dashboard screenshots
├── data/                        # Local data — excluded from Git (see .gitignore)
│   ├── raw/                     # Source CSV files (place files here before running)
│   └── processed/               # Cleaned master dataset & Star Schema CSV exports
├── docs/
│   ├── bi9-round2-requirements.pdf
│   └── bi9-round3-requirements.pdf
├── notebooks/
│   ├── 01_etl_data_pipeline.ipynb
│   ├── 02_diagnostic_business_analytics.ipynb
│   ├── 03_star_schema_data_modeling.ipynb
│   └── 04_strategic_financial_simulations.ipynb
├── .gitignore
├── CITATION.cff                 # Academic citation metadata
├── LICENSE                      # MIT License
├── data_dictionary.md           # Full schema specification for all datasets
├── requirements.txt
└── README.md
```

---

<div align="center">

*Made with 🐍 Python & 📊 Power BI for the BI9 Competition*

</div>