# 3-Statement Financial Forecast Excel Template & Scenario Planning Model

<img width="1349" height="790" alt="3-Statement Financial Forecast Excel Template dashboard and model preview" src="https://github.com/user-attachments/assets/22ff1c9b-e352-4578-b01d-716b4fb2a52f" />

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE) [![Platform](https://img.shields.io/badge/Platform-Excel%20Workbook%20%2B%20Browser%20Trial-informational.svg)](README.md) [![Tool Type](https://img.shields.io/badge/Tool-FP%26A%20Financial%20Decision%20Support-success.svg)](README.md)

**Looking for a robust 3-statement financial forecast Excel template?** This reusable **operating financial model** connects your sales pipeline, SaaS recurring revenue, operational delivery capacity, net working capital, and debt scheduling into a unified **three-statement financial projection** (Profit & Loss Statement, Balance Sheet, and Cash Flow Statement). Built for founders, CFOs, FP&A analysts, and RevOps leaders, it provides structured operational-to-financial decision support in a standard Excel workbook without enterprise software overhead.

> **Try the workflow:** [Open the Interactive Browser Trial Experience](https://hyvoid.github.io/-3-statement-financial-forecast/) — Explore a representative scenario-planning workflow for this forecasting problem in your browser. This trial demonstrates the problem-solving process; it does not include the full 11-sheet analysis, offline variance tracking, or workbook capabilities of the Excel model.
>
> **Use the Excel workbook:** [Get the Full 3-Statement Financial Model (`.xlsx`)](https://theseusworkshop.com/l/bsrbzf?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=3-statement-financial-model) — Unlocked, macro-free offline FP&A workbook built for repeated monthly rolling forecasts, offline variance analysis, permanent financial records, and investor audit trails. Backed by a **30-day, no-questions-asked money-back guarantee**.

---

## Browser Demo vs. Full Excel Workbook at a Glance

This repository covers one integrated 3-statement financial forecasting product with two ways to engage with it: a lightweight **Browser Demo** on GitHub Pages for testing the core decision flow, and the **Full Excel Workbook (`.xlsx`)** for running complete, repeatable financial planning on your own data.

| Capability / Component | Browser Demo (GitHub Pages Trial) | Full Excel Workbook (`.xlsx`) |
| --- | :---: | :---: |
| **Best For** | Exploring a representative operating-to-financial forecasting flow before downloading | Running monthly rolling forecasts, scenario planning, variance analysis, and board/investor reporting |
| **Privacy / Offline Use** | Runs in browser; use synthetic or de-identified assumptions only (do not assume local-only persistence without verifying implementation) | Runs 100% locally offline in Excel; full control over sensitive financial statements and pipeline data |
| **Save & Reuse Work** | Interactive browser trial only; not built for permanent financial records or recurring monthly refreshes | Reusable permanent working file with full version history, audit trails, and monthly rolling updates |
| **Workbook Architecture & Formulas** | Simplified representative web logic | Complete 11-sheet, unlocked, macro-free dynamic-array Excel architecture (zero hard-coded drivers) |
| **Recurring Revenue & Project Pipeline** | Guided illustrative scenario inputs | Full `Recurring_Revenue` churn/ARPU engine, `Project_Pipeline` funnel conversion, multi-period M0–M3 WIP realization, and 14-stream `Revenue_Schedule` |
| **Capacity Planning Engine** | High-level preview of operational logic | Full `Capacity_Planning` sheet translating opportunities and orders into workload hours, required FTEs, and explicit capacity gap/surplus warnings |
| **Working Capital & Debt Scheduling** | Simplified cash flow illustration | Complete `Working_Capital` module (DSO/AR, DPO/AP, DIO/Inventory, WIP, NWC, and $\Delta\text{NWC}$) plus multi-tranche `Debt_Schedule` amortization and interest |
| **3-Statement Integration & Controls** | Representative summary outputs | Full integrated P&L, Balance Sheet, and Cash Flow Statement (`Three_Statements`) with automated Balance Sheet reconciliation check, `Scenario_Sensitivity`, and `Management_Dashboard` |
| **Access & Commercial Terms** | Free browser trial; no signup or installation | Paid one-time purchase via Theseus Workshop (includes 30-day, no-questions-asked money-back guarantee) |

- **Explore the representative flow:** [Launch the Browser Demo](https://hyvoid.github.io/-3-statement-financial-forecast/)
- **Download the complete model:** [Get the Full Excel Workbook (`.xlsx`)](https://theseusworkshop.com/l/bsrbzf?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=3-statement-financial-model)

---

## What It Helps You Track

This financial forecasting workbook is designed to answer the operational and financial questions CFOs, founders, and finance teams face when top-line growth must translate into deliverable workload and sustainable cash flow.

| User Question / FP&A Pain Point | What the Workbook Handles | Result or Decision Supported |
| --- | --- | --- |
| **Unpredictable SaaS MRR / ARR** | Models opening recurring customer counts alongside annual churn, renewal probabilities, and ARPU assumptions (`Recurring_Revenue`). | Projects net active customer trajectory and monthly recurring recognized revenue. |
| **Disconnected Sales Pipeline & Revenue Timing** | Converts CRM leads into qualified opportunities, quoted projects, and won orders with configurable lag times and a multi-period M0–M3 WIP realization curve (`Project_Pipeline`, `Revenue_Schedule`). | Distinguishes booked contract value from recognized project revenue across 14 standardized business streams. |
| **Blind Spots in Delivery Resource & Capacity Planning** | Translates projected opportunities and won orders into required work hours using role effort, standard monthly hours, and productive utilization (`Capacity_Planning`). | Calculates required operational FTEs and flags explicit capacity gaps or surpluses before over-committing delivery teams. |
| **Inaccurate EBITDA & Margin Projections** | Links consolidated recognized revenue directly to material costs, direct labor (COGS), and fixed/variable OpEx (`Operating_Model`). | Produces realistic monthly gross margins and operating EBITDA tied to underlying operational volume. |
| **Cash Flow Squeezes from Working Capital** | Applies DSO, DPO, and DIO assumptions alongside cumulative project WIP balances (`Working_Capital`). | Quantifies ending AR, AP, inventory, WIP, and $\Delta\text{NWC}$ cash absorption or release each month. |
| **Mismanaged Debt Service & Liquidity Planning** | Schedules debt drawdowns, principal amortization, and interest expense across facilities and feeds them into integrated financial statements (`Debt_Schedule`, `Three_Statements`). | Tracks monthly net cash movement, debt-service pressure, liquidity runway, and Balance Sheet reconciliation integrity. |

*Note: The Browser Demo lets you walk through a representative subset of these relationships interactively; the full 11-sheet tracking, 14-stream revenue consolidation, and reconciled three-statement outputs are included in the Excel workbook.*

---

## Quick Start Workflow

This workbook replaces the cycle of rebuilding ad-hoc spreadsheets every month. It is structured around a **"set once, refresh periodically"** FP&A workflow:

1. **Configure Central Assumptions (`Control_Assumptions`):** Set your forecast start date, projection horizon (e.g., 12-month or 24-month rolling), and active scenario (`Base`, `Upside`, or `Downside`). Define recurring churn/ARPU, sales funnel conversion rates, M0–M3 WIP realization weights, standard FTE delivery hours, working-capital days (DSO, DPO, DIO), tax/cost ratios, and debt terms.
2. **Enter Operational Drivers & Opening Balances:** Input the baseline data you already track in your CRM, ERP, or HR records—current recurring customer counts, monthly top-of-funnel leads, average quote values, opening delivery headcount, opening Balance Sheet balances, and existing debt facilities.
3. **Review Automated 3-Statement Projections:** Let the workbook's dynamic-array formulas propagate your inputs automatically across the entire operating-to-financial chain:
   **Sales Pipeline → Booked Orders → Revenue Recognition → FTE Capacity → COGS & OpEx → Working Capital Dynamics → Debt Servicing → Three Statements**
4. **Run Scenario Analysis & Inspect Management Views:** Switch scenarios via `Active_Scenario_Index` and review `Scenario_Sensitivity` and `Management_Dashboard`. Identify upcoming capacity bottlenecks, working-capital cash traps, or liquidity shortfalls before committing to new hiring, CapEx, or sales expansion.

> **Browser Demo vs. Workbook Workflow Note:** You can preview representative steps from Steps 1, 3, and 4 in the [Browser Demo](https://hyvoid.github.io/-3-statement-financial-forecast/) using sample assumptions. Entering your full operational history, customizing all 13 global input sets, maintaining monthly rolling actuals, and auditing the reconciled 11-sheet Balance Sheet require the [Full Excel Workbook (`.xlsx`)](https://theseusworkshop.com/l/bsrbzf?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=3-statement-financial-model).

---

## The Business Logic & Methodology

A reliable **three-statement financial forecast model** should do more than project revenue, expenses, and cash independently. It should make the causal chain between daily operating decisions and long-term financial statements visible, auditable, and easy to challenge in a boardroom.

Rather than treating the P&L as an isolated top-down growth curve, this model enforces the chronological sequence through which commercial activity actually turns into cash:

```text
Lead → Qualified Opportunity → Quoted Project → Won Order → Delivery Workload
→ WIP / Progress → Recognized Revenue (ASC 606) → Accounts Receivable → Cash Collection
```

The methodology integrates five linked FP&A pillars:

1. **Centralized Scenario Planning:** Base, Upside, and Downside cases adjust upstream conversion assumptions from a single control index rather than forcing teams to maintain separate disconnected workbooks.
2. **Pipeline-to-Revenue Realization:** Recurring contracts evolve via churn and renewal mechanics, while project bookings pass through lag assumptions and a multi-period WIP realization schedule before entering P&L revenue.
3. **Workload-Based Capacity Planning:** Opportunities and won orders generate explicit effort hours compared against productive FTE availability, ensuring growth plans are tested against physical execution limits.
4. **Operating Working-Capital Dynamics:** AR, inventory, WIP, and AP balances move dynamically with revenue, material costs, and unbilled project progress, translating operational growth into concrete cash requirements.
5. **Integrated Debt & Three-Statement Reconciliation:** Financing drawdowns, principal amortization, and interest flow directly into the P&L, Balance Sheet, and Cash Flow Statement with an automated reconciliation check (`Assets - Liabilities - Equity = 0.00`).

### The Industry Logic Behind Integrated 3-Statement Modeling (and 3 Costly Blind Spots)

> **Operational decisions create financial statements—not the other way around.** A signed contract is not recognized revenue, recognized revenue does not guarantee delivery capacity, and positive EBITDA does not equal cash in the bank.

Most spreadsheet forecasts fail before the finance team finishes building the Cash Flow Statement because three common blind spots survive ordinary review:

#### Blind Spot 1: Contract Value Mistaken for Current Revenue ("Timing Distortion")
- **What happens in practice:** A sales director closes a strong quarter of project bookings, and near-term revenue forecasts are raised immediately based on total signed contract value.
- **Why the common approach fails:** Multi-month project work is delivered across periods. Treating signed orders as immediate P&L revenue conflates commercial bookings with accounting revenue recognition.
- **The consequence:** Short-term EBITDA looks artificially strong, encouraging management to commit to fixed overhead or hiring ahead of actual revenue realization.
- **How this workbook addresses it:** `Project_Pipeline` separates **orders booked** from **revenue recognized**, releasing contract value across months M0–M3 via a centrally controlled WIP realization schedule.

| Illustrative Example (New Project Orders) | Unadjusted Bookings Forecast | WIP Timing-Adjusted Forecast |
| --- | ---: | ---: |
| New project orders booked | `$500,000` | `$500,000` |
| Month-0 recognized revenue (20% M0 weight) | `$500,000` | `$100,000` |
| Deferred later-period revenue (M1–M3) | `$0` | `$400,000` |
| Immediate EBITDA signal | Overstated | Aligned with delivery timing |

#### Blind Spot 2: Capacity-Blind Growth Forecasting ("Phantom Delivery")
- **What happens in practice:** Management approves an aggressive pipeline expansion because incremental revenue improves projected operating margins on paper.
- **Why the common approach fails:** Standard pipeline-to-P&L models convert leads into revenue without testing whether existing staff can actually qualify and deliver the additional workload.
- **The consequence:** Negative capacity gaps turn into delivery delays, missed milestones, contractor emergencies, quality issues, and margin erosion.
- **How this workbook addresses it:** `Capacity_Planning` converts qualified opportunities and won orders into required work hours, divides by productive hours per FTE, and reports an explicit **capacity gap or surplus** so management can plan hiring, outsourcing, or intake limits in advance.

#### Blind Spot 3: Treating EBITDA as Available Cash ("Profit-Without-Cash Squeeze")
- **What happens in practice:** Leadership greenlights expansion spending or capital commitments because projected monthly EBITDA stays comfortably positive.
- **Why the common approach fails:** Accounting profitability ignores the timing gap between incurring delivery costs and collecting customer receivables, as well as capital tied up in WIP, inventory, and debt principal repayments.
- **The consequence:** A fast-growing, profitable business can experience an unexpected liquidity crunch or breach debt covenants while reporting healthy P&L margins.
- **How this workbook addresses it:** `Working_Capital` and `Debt_Schedule` explicitly calculate monthly $\Delta\text{NWC}$ (AR, inventory, WIP, AP) alongside debt drawdowns, principal amortization, and interest before computing net cash movement and verifying Balance Sheet reconciliation in `Three_Statements`.

### Why Understanding Integrated Forecasting Is Easy — But Applying It Yourself Breaks Down

Understanding that sales, headcount, working capital, and debt are connected is straightforward. Keeping all of those moving parts mathematically synchronized across a 12- to 24-month rolling forecast in an ad-hoc spreadsheet is where manual models usually break.

| Interacting Factor | What Goes Wrong in a DIY Spreadsheet / Manual Process | How This Workbook Handles It |
| --- | --- | --- |
| **Sales Funnel Conversion & Lag Timing** | Conversion rates and quote-to-order lags are hard-coded inside individual monthly columns, breaking whenever assumptions change. | Centralizes conversion matrices and lag parameters in `Control_Assumptions` and drives `Project_Pipeline` dynamically. |
| **Multi-Period WIP Revenue Realization** | Staggering M0–M3 recognition across overlapping monthly order cohorts requires complex offset formulas that are prone to copy-paste errors. | Applies a centrally controlled M0–M3 WIP realization schedule using dynamic-array `LET` formulas and tracks unbilled cumulative balances automatically. |
| **Workload-to-FTE Capacity Linkage** | Headcount is modeled as a static HR table detached from sales volume, hiding staffing bottlenecks during growth spikes. | Derives role-specific required FTEs directly from pipeline opportunities and won orders in `Capacity_Planning` and compares them against available capacity. |
| **Working Capital Cash Absorption** | Analysts estimate cash flow with rough EBITDA-to-cash rules of thumb, missing how DSO, DPO, DIO, and project WIP shift cash timing across months. | Links `Revenue_Schedule`, `Operating_Model`, and `Project_Pipeline` into `Working_Capital` to compute ending AR, AP, inventory, WIP, and period-over-period $\Delta\text{NWC}$. |
| **Debt Amortization & Interest Feedback** | Loan schedules live in separate tabs or static tables, causing interest expense and principal repayments to fall out of sync with P&L and Cash Flow. | Connects `Debt_Schedule` directly to both P&L interest expense and financing cash flows while updating closing Balance Sheet liabilities. |
| **Scenario Switching & Balance Sheet Integrity** | Comparing Base, Upside, and Downside cases requires saving three separate files, and Balance Sheets often rely on manual "plug" lines to reconcile. | Uses a single `Active_Scenario_Index` to transmit scenarios across the model and enforces an automated zero-difference check (`Assets - Liabilities - Equity = 0.00`) in `Three_Statements`. |

### Traditional FP&A Spreadsheets vs. This Workbook

| Forecasting Challenge | Common DIY / Traditional Spreadsheet Approach | How This Workbook Handles It |
| --- | --- | --- |
| **Testing whether sales growth can be delivered** | Applies a flat top-line growth rate across months without linking to operational headcount. | Translates CRM leads, opportunities, and won orders into role workload and required FTEs in `Capacity_Planning`. |
| **Timing project revenue recognition** | Recognizes full contract value in the month of signing or maintains manual project-by-project schedules. | Separates booked contract value from recognized revenue via a standardized M0–M3 WIP realization curve in `Project_Pipeline`. |
| **Connecting profitability to actual operations** | Projects P&L margins using fixed historical percentages disconnected from revenue mix. | Consolidates 14 recurring and project revenue streams in `Revenue_Schedule` and maps them directly to materials, direct labor, and OpEx in `Operating_Model`. |
| **Estimating funding needs during growth** | Uses EBITDA as a rough proxy for cash generation, leaving working-capital swings unmodeled. | Explicitly models AR, inventory, WIP, AP, $\Delta\text{NWC}$, CapEx, and debt service before projecting ending cash in `Three_Statements`. |
| **Verifying internal model consistency** | Relies on manual spot checks or balancing plug accounts when statements diverge. | Integrates P&L, Balance Sheet, and Cash Flow dynamically with a built-in Balance Sheet reconciliation check and centralized assumption validation. |

---

## Who Uses This Financial Model & Supported Scenarios

This workbook is engineered for operators and finance professionals who need integrated operating-to-financial rigor without implementing six-figure enterprise FP&A software (such as Anaplan, Adaptive Planning, or Planful).

### Intended Users
- **Startup Founders & CEOs:** Prepare grounded, capacity-aware fundraising projections and use-of-funds models rather than disconnected top-down hockey-stick charts.
- **Fractional CFOs & FP&A Analysts:** Deliver clean, auditable, unlocked `.xlsx` scenario planning and rolling forecast models to clients without recurring platform fees.
- **RevOps & Sales Directors:** Bridge CRM pipeline bookings and actual accounting revenue timing while testing how pipeline changes affect delivery capacity.
- **Agency Owners & Project-Led Service Operators:** Align billable hours, project backlogs, WIP balances, and staffing plans to prevent burnout or premature over-hiring.

### Core Supported FP&A Use Cases
- **Annual Operating Plan (AOP) Creation:** Ground annual budgets in physical delivery capacity and working-capital realities rather than arbitrary top-line targets.
- **Fundraising & Investor Due Diligence:** Show clearly how new capital will be absorbed by receivables, WIP, hiring ramp-up, and debt obligations.
- **Cash Flow Stress Testing:** Identify which month a downside scenario creates a liquidity pinch, requires credit line drawdowns, or pressures debt service.
- **Sales & Operations Planning (S&OP):** Align sales targets with delivery bandwidth and cash availability in a single shared model.

### Best-Fit Business Models & Scope Boundaries
- **Best fit:** Businesses combining recurring service/SaaS/maintenance contracts with project-based engineering, installation, consulting, or agency work—especially where lead pipelines have measurable stage conversions, FTE capacity constrains growth, and customer/supplier payment terms create working-capital timing gaps.
- **Out of scope:** This workbook is a forecasting and decision-support tool. It is **not** designed to replace general ledger accounting software (e.g., QuickBooks, Xero), ERP systems, payroll processing, or statutory tax filing.

---

## Technical Details

<details>
<summary>Expand for workbook architecture, sheet map, inputs/outputs, worked example, Excel formulas, and validation rules</summary>

### Scope Note: Browser Demo vs. Excel Workbook Architecture

The technical architecture documented below describes the **11-sheet Full Excel Workbook (`.xlsx`)**. The GitHub Pages Browser Demo implements a simplified, bounded web representation of the operating-to-financial flow so visitors can test the concept interactively without requiring Excel; it does not replicate all 11 tabs, dynamic-array structures, or full three-statement audit schedules.

---

### Workbook Architecture

The Excel workbook is structured as a directional operating-to-financial model that separates **assumptions, operating drivers, calculation engines, financial integration, and management outputs** rather than mixing calculations into reporting sheets.

```text
                    CONTROL & ASSUMPTIONS
                            │
          ┌─────────────────┼─────────────────┐
          │                 │                 │
          ▼                 ▼                 ▼
   RECURRING REVENUE   PROJECT PIPELINE   DEBT SCHEDULE
          │                 │                 │
          │                 ▼                 │
          │          CAPACITY PLANNING       │
          │                 │                 │
          └────────────┬────┴─────────────────┘
                       ▼
                REVENUE SCHEDULE
                       │
                       ▼
                OPERATING MODEL
                       │
                       ├───────────────┐
                       ▼               ▼
                WORKING CAPITAL   DEBT / INTEREST
                       │               │
                       └───────┬───────┘
                               ▼
                       THREE STATEMENTS
                               │
                 ┌─────────────┴─────────────┐
                 ▼                           ▼
        SCENARIO / SENSITIVITY       MANAGEMENT DASHBOARD
```

---

### Sheet Map

| Sheet | Role | Primary Output |
| --- | --- | --- |
| `Control_Assumptions` | Central control and assumption layer | Scenario, conversion, timing, capacity, working-capital, tax, cost, and debt assumptions |
| `Recurring_Revenue` | Recurring-service engine | Active contract base and recurring recognized revenue |
| `Project_Pipeline` | Sales funnel and project realization engine | Opportunities, orders, contract value, and WIP revenue |
| `Capacity_Planning` | Workload-to-FTE engine | Required FTE and capacity gap/surplus |
| `Revenue_Schedule` | Revenue consolidation layer | Standardized monthly revenue across 14 business streams |
| `Operating_Model` | Cost and operating-profit layer | COGS, direct labor, OpEx, gross margin, EBITDA |
| `Working_Capital` | Balance-sheet operating driver | AR, inventory, WIP, AP, NWC, and $\Delta\text{NWC}$ |
| `Debt_Schedule` | Financing engine | Drawdowns, repayment, closing debt, and interest |
| `Three_Statements` | Financial integration layer | P&L, Balance Sheet, Cash Flow, and Balance Sheet check |
| `Scenario_Sensitivity` | Scenario comparison | Base / Upside / Downside transmission |
| `Management_Dashboard` | Management presentation | EBITDA, capacity, revenue mix, liquidity, and operating indicators |

---

### Central Assumption Design

The workbook follows a **zero-hardcoding, single-point-maintenance** principle across eight primary parameter groups:

| Group | Main Variables |
| --- | --- |
| Model Control | Active scenario, forecast start date, forecast periods |
| Recurring Services | Churn, renewal, ARPU |
| Project Funnel | Lead-to-opportunity and quote-to-order conversion |
| Sales Timing | Quote-to-order lag and average project value |
| WIP Realization | M0–M3 project revenue realization curve |
| Capacity | Standard effort hours, monthly productive hours, utilization |
| Working Capital | Debtor, creditor, and inventory days |
| Financing & Costs | Debt terms, tax rate, material ratio, salary, fixed OpEx |

The active scenario is selected through `Active_Scenario_Index`:

```text
1 = Base
2 = Upside
3 = Downside
```

Changing `Active_Scenario_Index` updates the conversion-rate assumptions consumed downstream throughout the model.

---

### Global Input Inventory

| ID | Input | Source |
| --- | --- | --- |
| `IN-01` | `Active_Scenario_Index` | Management / analyst |
| `IN-02` | `Funnel_Conversion_Rates` | RevOps |
| `IN-03` | `Quote_To_Order_Lag_Days` | RevOps |
| `IN-04` | `WIP_Realization_Schedule` | Project delivery |
| `IN-05` | `Role_Effort_Hour_Per_Order` | Operations |
| `IN-06` | `Working_Capital_Days_Input` | Finance |
| `IN-07` | `Debt_Contract_Parameters` | Finance |
| `IN-08` | `Intercompany_Loan_WriteOff` | Finance |
| `IN-09` | `Historical_Customer_Base` | Recurring-services team |
| `IN-10` | `Pipeline_Raw_Leads_Volume` | Marketing / Sales |
| `IN-11` | `Average_Quote_Value` | RevOps |
| `IN-12` | `Base_Headcount_Opening` | HR |
| `IN-13` | `Opening_Balance_Sheet_Data` | Finance |

---

### Global Output Inventory

| ID | Output | Decision Use |
| --- | --- | --- |
| `OUT-01` | `Recurring_Net_Active_Base` | Recurring customer-base trajectory |
| `OUT-02` | `Recurring_Recognized_Rev` | Recurring P&L revenue |
| `OUT-03` | `Project_Derived_Orders` | New project demand and contract value |
| `OUT-04` | `WIP_Released_Revenue` | Timing of project revenue |
| `OUT-05` | `Required_Operational_FTE` | Staffing requirement |
| `OUT-06` | `Capacity_Gap_Surplus` | Hiring / outsourcing / sales-capacity warning |
| `OUT-07` | `Total_Standardized_Revenue` | Unified revenue driver |
| `OUT-08` | `COGS_And_Direct_Labor` | Gross-profit calculation |
| `OUT-09` | `Operating_Expenses_Opex` | Operating-cost burden |
| `OUT-10` | `Ending_AR_Debtors` | Receivables funding requirement |
| `OUT-11` | `Ending_WIP_Balance` | Project capital tied up in WIP |
| `OUT-12` | `Delta_Working_Capital` | Cash-flow adjustment |
| `OUT-13` | `Debt_Principal_Repayment` | Financing cash outflow |
| `OUT-14` | `Debt_Interest_Expense` | Financing cost |
| `OUT-15` | `P&L_EBITDA` | Operating profitability |
| `OUT-16` | `CFS_Net_Cash_Movement` | Monthly liquidity movement |
| `OUT-17` | `Balance_Sheet_Check_Diff` | Model integrity control |

---

### Data Dependency Principle

```text
Manual Assumptions
        ↓
Operating Drivers
        ↓
Dynamic Calculation Engines
        ↓
Unified Revenue / Cost Layers
        ↓
Working Capital + Financing
        ↓
Three Statements
        ↓
Scenario Analysis + Management Outputs
```

Downstream sheets consume calculated outputs rather than recreating business logic independently, preventing competing definitions of revenue, cost, or cash flow inside the same workbook.

---

### Worked Example Scenario

Consider a project-led service business entering a 12-month growth period:

- **Top-of-funnel leads:** `1,200` new project leads.
- **Active scenario conversions:** `35%` lead-to-opportunity conversion and `25%` quote-to-order conversion, yielding approximately **420 qualified opportunities** and **105 won orders** before detailed timing distribution.
- **Average project value:** `$20,000`, producing `$2,100,000` in contracted order value ($105 \times \$20,000 = \$2,100,000$).

Instead of recognizing the entire `$2.1M` upon signing, the workbook applies the WIP realization curve (`M0 = 20%`, `M1 = 40%`, `M2 = 30%`, `M3 = 10%`):

| Period | Recognition Weight | Recognized Revenue |
| --- | ---: | ---: |
| M0 | 20% | `$420,000` |
| M1 | 40% | `$840,000` |
| M2 | 30% | `$630,000` |
| M3 | 10% | `$210,000` |
| **Total** | **100%** | **`$2,100,000`** |

From there, `Capacity_Planning` tests whether existing productive FTE hours can handle the 420 opportunities and 105 won orders, while `Working_Capital` and `Debt_Schedule` calculate how much cash must be funded while that revenue is delivered and collected.

---

### Formula Reference

#### Recurring Revenue Engine

**Monthly churn**

```excel
=LET(
    Opening_Base,C10:C16,
    Annual_Churn,Control_Assumptions!$C$11:$C$17,
    ROUND(Opening_Base*(Annual_Churn/12),0)
)
```

**Recurring recognized revenue**

```excel
=LET(
    Active_Contracts,D26:D32,
    Annual_ARPU,Control_Assumptions!$E$11:$E$17,
    ROUND(Active_Contracts*(Annual_ARPU/12),2)
)
```

#### Project Pipeline Engine

**Scenario-driven opportunity conversion**

```excel
=LET(
    Current_Scenario,Control_Assumptions!$C$4,
    Conv_Matrix,Control_Assumptions!$C$21:$E$27,
    Active_Rate,
        CHOOSE(
            Current_Scenario,
            INDEX(Conv_Matrix,,1),
            INDEX(Conv_Matrix,,2),
            INDEX(Conv_Matrix,,3)
        ),
    ROUND(C10:Z16*Active_Rate,0)
)
```

**Project revenue realization (M0–M3 WIP curve)**

```excel
=LET(
    w0,Control_Assumptions!$C$41,
    w1,Control_Assumptions!$D$41,
    w2,Control_Assumptions!$E$41,
    w3,Control_Assumptions!$F$41,
    Orders_t0,C40:C46,
    Orders_t1,IFERROR(OFFSET(C40:C46,0,-1),0),
    Orders_t2,IFERROR(OFFSET(C40:C46,0,-2),0),
    Orders_t3,IFERROR(OFFSET(C40:C46,0,-3),0),
    ROUND(
        Orders_t0*w0+
        Orders_t1*w1+
        Orders_t2*w2+
        Orders_t3*w3,
        2
    )
)
```

#### Capacity Planning

**Required FTE**

```excel
=LET(
    Opps_Total,
        BYCOL(Project_Pipeline!C20:Z26,LAMBDA(col,SUM(col))),
    Orders_Total,
        BYCOL(Project_Pipeline!C30:Z36,LAMBDA(col,SUM(col))),
    Q_Effort,Control_Assumptions!$C$45,
    I_Effort,Control_Assumptions!$D$46,
    Std_Hours,Control_Assumptions!$C$47,
    Util_Rate,Control_Assumptions!$C$48,
    Available_Hours_Per_FTE,
        Std_Hours*Util_Rate,
    Q_FTE_Vector,
        ROUND(
            (Opps_Total*Q_Effort)/
            Available_Hours_Per_FTE,
            1
        ),
    I_FTE_Vector,
        ROUND(
            (Orders_Total*I_Effort)/
            Available_Hours_Per_FTE,
            1
        ),
    VSTACK(Q_FTE_Vector,I_FTE_Vector)
)
```

**Capacity gap** (negative values indicate insufficient available capacity)

```excel
=LET(
    Total_Required,
        C14#+OFFSET(C14#,1,0),
    Available,C18:Z18,
    ROUND(Available-Total_Required,1)
)
```

#### Revenue and Operating Model

**Revenue aggregation**

```excel
=LET(
    Recurring_Block,Recurring_Revenue!D35:Z41,
    Project_Block,Project_Pipeline!C50:Z56,
    VSTACK(Recurring_Block,Project_Block)
)
```

**Total monthly revenue**

```excel
=BYCOL(C10#,LAMBDA(col,SUM(col)))
```

**EBITDA**

```excel
=LET(
    Rev,Revenue_Schedule!$C$24#,
    COGS,BYCOL(C12#,LAMBDA(col,SUM(col))),
    Opex,BYCOL(C20:Z21,LAMBDA(col,SUM(col))),
    Rev-COGS-Opex
)
```

#### Working Capital and Cash Flow

**AR, inventory, and AP**

```excel
=LET(
    Rev,Revenue_Schedule!$C$24#,
    Mat_Cost,Operating_Model!$C$12#,
    DSO,Control_Assumptions!$C$50,
    DPO,Control_Assumptions!$C$51,
    DIO,Control_Assumptions!$C$52,
    AR_Vector,ROUND(Rev*(DSO/30),2),
    AP_Vector,ROUND(Mat_Cost*(DPO/30),2),
    Inv_Vector,ROUND(Mat_Cost*(DIO/30),2),
    VSTACK(AR_Vector,Inv_Vector,AP_Vector)
)
```

**WIP balance**

```excel
=LET(
    Cum_Orders,
        SCAN(
            0,
            Project_Pipeline!$C$40#,
            LAMBDA(acc,val,acc+val)
        ),
    Cum_Rev,
        SCAN(
            0,
            Project_Pipeline!$C$50#,
            LAMBDA(acc,val,acc+val)
        ),
    ROUND(Cum_Orders-Cum_Rev,2)
)
```

**NWC movement ($\Delta\text{NWC}$)**

```excel
=LET(
    AR,C10#,
    Inv,C11#,
    AP,C12#,
    WIP,C14#,
    NWC,AR+Inv+WIP-AP,
    NWC_Prev,HSTACK(0,DROP(NWC,0,-1)),
    ROUND(NWC-NWC_Prev,2)
)
```

#### Debt Schedule and Three-Statement Integration

**Debt principal amortization**

```excel
=LET(
    Tenors,Control_Assumptions!$E$56:$E$58,
    Openings,Control_Assumptions!$C$56:$C$58,
    Monthly_Amort,ROUND(Openings/Tenors,2),
    MAKEARRAY(
        ROWS(Tenors),
        Control_Assumptions!$C$6,
        LAMBDA(r,c,INDEX(Monthly_Amort,r,1))
    )
)
```

**Interest expense**

```excel
=LET(
    Rates,Control_Assumptions!$D$56:$D$58,
    Avg_Debt,(C10:Z12+C26:Z28)/2,
    ROUND(Avg_Debt*(Rates/12),2)
)
```

**Net cash movement & Balance Sheet reconciliation**

```text
Net_Cash_Movement = Net_Income + D&A - Delta_NWC - Capex + New_Debt - Principal_Repayment
Assets - Liabilities - Equity = 0.00
```

---

### Validation Rules

| Field / Control | Validation Rule | Error Behavior |
| --- | --- | --- |
| `Active_Scenario_Index` | Must resolve to Base (1), Upside (2), or Downside (3) | Invalid index prevents reliable scenario selection |
| `Forecast_Start_Date` | Must be a valid Excel date | Invalid date breaks the forecast timeline |
| `Forecast_Periods` | Must be a positive forecast horizon | Invalid period count breaks dynamic-array width |
| Churn / Renewal Rates | Must be valid percentage assumptions | Invalid values distort recurring-base projection |
| Funnel Conversion Rates | Must remain within a logical percentage range | Out-of-range values distort pipeline conversion |
| WIP Realization Curve | M0–M3 percentages should total 100% | Incomplete realization produces incorrect revenue timing |
| Monthly Standard Hours | Must be positive | Zero or negative basis invalidates FTE calculations |
| Productive Utilization | Must be a valid percentage | Invalid utilization distorts required FTE |
| Working-Capital Days | Must be non-negative operational assumptions | Invalid days distort AR, inventory, or AP |
| Debt Tenor | Must be positive | Invalid tenor breaks principal amortization |
| Debt Interest Rate | Must be a valid percentage | Invalid rate distorts finance expense |
| Opening Balance Sheet | Must reconcile to the forecast starting point | Incorrect opening balances propagate into all three statements |
| Balance Sheet Check | Assets minus liabilities and equity must reconcile to `0.00` | Non-zero difference flags an integration error for investigation |

---

### Cross-Verification

Implementation cross-verification covered the 13 principal global inputs, 17 global output fields, and 22 core dynamic-array formulas across the 11-sheet architecture, confirming centralized referencing with no hard-coded tax, working-capital, or interest-rate assumptions in the reviewed core formulas.

</details>

---

## Questions, Feedback & Ongoing Product Updates

This product is maintained and improved through practical use and user feedback. If you use the model, you can ask questions, suggest workflow improvements, report reproducible calculation issues, or follow product updates through the routes below.

- **Questions & workflow fit:** [Ask a question](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
- **Ideas & improvements:** [Suggest an improvement](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Report a bug or issue:** Use the **Report a bug** issue form in this repository. Include the tool / workbook version, affected workflow area, expected vs. actual result, and reproducible steps.
- **Product updates & changelog:** [Follow product updates](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

*Privacy & data handling reminder: Share synthetic or adequately de-identified examples only. Do not publish raw workbooks, source exports, actual company financial statements, bank or lender data, investor materials, board forecasts, customer pipelines, payroll records, confidential financing terms, credentials, or personal data in public GitHub issues or discussions. For browser-based trials, do not infer data storage, transmission, or retention behavior from the user interface alone—verify the current implementation and use synthetic data only when uncertain.*

---

## About Theseus Workshop

**Practical industry frameworks, simplified into everyday Excel tools.**

Theseus Workshop turns established business and operational logic into practical, lightweight decision tools. Our focus is to make structured financial and operational analysis accessible through familiar spreadsheets, with clear workflows and without unnecessary software complexity.

- **Get this tool:** [Theseus Workshop Product Page](https://theseusworkshop.com/l/bsrbzf?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=3-statement-financial-model)
- **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com)

### Companion Tools

Related FP&A, cash flow, and financial modeling tools that support adjacent planning decisions:

- **[rolling-cashflow-forecast](https://github.com/HyVoid/rolling-cashflow-forecast)** — Forecast short-to-medium-term liquidity under changing operational and financial assumptions when cash flow visibility is tight.
- **[startup-financial-model-excel](https://github.com/HyVoid/startup-financial-model-excel)** — Forecast multi-year cash burn, runway, unit economics, and fundraising dilution from bottom-up cohort and headcount assumptions.
- **[saas-finance-mrr-burn-rate-excel](https://github.com/HyVoid/saas-finance-mrr-burn-rate-excel)** — Track weekly cash burn pacing, MRR/ARR waterfall variance, retention metrics, and payroll costs against budget before month-end close.
- **[multi-entity-expense-allocation](https://github.com/HyVoid/multi-entity-expense-allocation)** — Distribute shared supplier invoices and corporate overhead across multiple legal entities and operating assets using configurable allocation methodologies.
- **[Revenue-Management-Decision-Engine](https://github.com/HyVoid/Revenue-Management-Decision-Engine)** — Govern pricing adjustments through configurable guard rails to protect margins and prevent unnecessary revenue volatility.

---

## License

The documentation and repository assets published in this GitHub repository are released under the **Apache License 2.0**. See the [`LICENSE`](LICENSE) file for the complete license terms.

The paid Excel workbook (`.xlsx`) distributed through the Theseus Workshop product page is governed by its applicable commercial purchase and usage terms.

---

## Stay Connected with Theseus Workshop

This workbook is part of a wider collection of practical tools for recurring business decisions. **Theseus Workshop** turns established business and industry logic into straightforward Excel tools that everyday operators can use—without unnecessary software complexity.

If you would like to hear about new tools, practical workflow ideas, and updates from our work, you are welcome to follow along *(completely optional)*:

1. **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com)
2. **Read the Journal:** [learn the magic here](https://blog.theseusworkshop.com/)
3. **subscribe to our latest updates:** [let's see what's cool next](https://theseusworkshop.com/subscribe)

Thank you again for being part of **Theseus Workshop**. We hope this workbook makes your financial planning clearer, smoother, and more rewarding.
