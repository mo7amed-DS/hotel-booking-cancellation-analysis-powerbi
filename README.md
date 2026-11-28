# 🏨 Hotel Booking & Cancellation Analysis (Power BI)

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Advanced-blue?style=for-the-badge)
![Data Modeling](https://img.shields.io/badge/Data%20Modeling-Star%20Schema-1E293B?style=for-the-badge)

## 📌 Project Overview & Business Problem
A hospitality group operating two property types (**City Hotel** and **Resort Hotel**) experienced severe revenue volatility driven by high booking cancellation rates. 

The objective of this project is to build an end-to-end Business Intelligence solution—starting from a raw denormalized dataset of **119,390 bookings**—to diagnose the root causes of cancellations, quantify the exact financial exposure (**Lost Revenue**), and deliver actionable revenue management recommendations.

---

## 📊 Executive Dashboard Preview
![Hotel Booking & Cancellation Dashboard](images/dashboard_overview.png)

### Key Performance Indicators (KPIs)
| Metric | Value | Business Context |
| :--- | :---: | :--- |
| **Total Bookings** | **119,390** | Overall demand volume across both hotel types |
| **Canceled Bookings** | **44,224** | Total unfulfilled reservations |
| **Cancellation Rate %** | **37.04%** | Critically above typical hospitality benchmarks (15–20%) |
| **Realized ADR** | **€ 99.99** | Average Daily Rate calculated strictly on confirmed stays (`is_canceled = 0`) |
| **Lost Revenue (At Risk)** | **€ 16.73M** | Gross potential room revenue lost to cancellations (`€16,727,237`) |

---

## 🛠️ End-to-End Analytical Workflow

### 1. Data Preparation & ETL (Power Query & M Language)
The original dataset (`Hotel Booking Demand` from Kaggle) arrived as a single flat file containing over 30 columns. The following transformations were applied in Power Query:
* **Primary Key Generation:** Added a unique `Booking_ID` index column to define explicit booking-level granularity.
* **Date Engineering (M Language):** Combined split arrival date fields (`year`, `month`, `day`) into a single typed `Date` column using `Date.FromText()` and removed redundant date/week attributes from the fact table.
* **Analytical Null Handling:** Treated `null` values in `agent` and `company` as meaningful business categories rather than missing data—replacing nulls with `0` and mapping them in dimension tables to `"Direct Booking"` and `"Personal/Leisure"` respectively.
* **Surrogate Keys:** Converted repeated text fields (`Room Type`, `Meal`, `Channel`) into integer surrogate keys to reduce memory footprint and improve VertiPaq compression.
* **Pragmatic Modeling (Avoiding Over-Normalization):** Retained low-cardinality categorical attributes (`deposit_type`, `customer_type`, `reservation_status`) directly inside the fact table, leveraging Power BI's dictionary encoding without adding unnecessary relationship overhead.

### 2. Data Modeling (Star Schema)
Normalized the flat file into a clean **Star Schema** with strict single-directional `1-to-Many` filter flow from dimensions to `Fact_Bookings`:
* **Fact Table:** `Fact_Bookings` (narrow design containing foreign keys, stay nights, `adr`, `lead_time`, and `is_canceled`).
* **Dimension Tables:** `Dim_Calendar` (built dynamically via DAX `CALENDARAUTO()` and marked as Date Table), `Dim_Rooms`, `Dim_Channels`, `Dim_Meals`, `Dim_Countries`, `Dim_Agent`, `Dim_Company`.
* **Role-Playing Dimension:** Linked `Dim_Rooms` to `Fact_Bookings` via an **active relationship** on `Reserved_Room_ID` and an **inactive relationship** on `Assigned_Room_ID` to support room upgrade/downgrade analysis with `USERELATIONSHIP()`.

![Data Model Star Schema](images/data_model_star_schema.png)

### 3. DAX Measures & Calculated Columns
All measures were organized inside a dedicated `_Measures` table following Measure Branching best practices:

```dax
Total Bookings = COUNTROWS(fact_table)

Canceled Bookings = SUM(fact_table[is_canceled])

Cancellation Rate % = DIVIDE([Canceled Bookings], [Total Bookings], 0)

-- Business Logic: Realized ADR excludes canceled bookings so unpaid rates never distort pricing KPIs
Average Daily Rate = 
CALCULATE(
    AVERAGE(fact_table[adr]),
    fact_table[is_canceled] = 0
)

-- Revenue at Risk: Row-level iteration across total stay nights × ADR for canceled reservations
Lost Revenue = 
CALCULATE(
    SUMX(
        fact_table,
        (fact_table[stays_in_weekend_nights] + fact_table[stays_in_week_nights]) * fact_table[adr]
    ),
    fact_table[is_canceled] = 1
)
Lead Time Category = 
SWITCH(
    TRUE(),
    fact_table[lead_time] <= 30, "1. 0-30 Days (Last Minute)",
    fact_table[lead_time] <= 60, "2. 31-60 Days",
    fact_table[lead_time] <= 90, "3. 61-90 Days",
    fact_table[lead_time] > 90,  "4. Over 90 Days",
    "Unknown"
)
```
🔍 Key Business Insights
City Hotel Drives the Cancellation Crisis: City Hotels record a 41.73% cancellation rate—nearly 14 percentage points higher than Resort Hotels (27.76%), reflecting higher volatility among urban and transient travelers.

Strong Positive Correlation Between Lead Time and Cancellations: Cancellation risk escalates sharply with booking horizon—from 18.56% (0–30 Days, 39K bookings) to 36.38% (31–60 Days), 39.47% (61–90 Days), and peaking at 50.65% for bookings made Over 90 Days in advance (which also represent the largest volume at 51K bookings).

Cancellation Rate vs. Financial Exposure by Segment:

Online TA is the single largest source of financial leakage at €10.23M (61.1% of total lost revenue across 56,477 bookings with a 36.72% cancellation rate).

Groups exhibit the highest cancellation rate at 61.06% (12,097 canceled out of 19,811 bookings), resulting in €2.80M in lost revenue.

Direct Bookings represent the healthiest commercial channel: the highest Realized ADR (€113.88) combined with the lowest cancellation rate (15.34%).

🎯 Actionable Recommendations
Introduce Deposit Policies for >90-Day Bookings: Mandate a partial non-refundable deposit or tiered prepayment policy for reservations booked more than 90 days ahead to deter speculative "placeholder" bookings (50.65% cancellation rate).

Restructure Group Allotment Contracts: Implement strict 30-day cut-off dates and release penalties for Tour Operators and Group bookings (61.06% cancellation rate) so unused room blocks return to inventory early enough to be resold.

Shift Online TA Demand to Direct Channels: Rather than offering deeper discounts on Online TA platforms (which already charge high commissions and drive €10.23M in lost revenue), run in-house loyalty campaigns targeting Online TA guests during their stay with exclusive direct-booking perks for future visits.
