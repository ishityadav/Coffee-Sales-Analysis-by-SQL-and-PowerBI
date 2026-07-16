<img width="1037" height="582" alt="Screenshot 2026-07-16 at 7 16 45 PM" src="https://github.com/user-attachments/assets/c7c00967-c1ae-4c85-bcff-81652d0cf2d3" />
<img width="1046" height="587" alt="Screenshot 2026-07-16 at 7 17 22 PM" src="https://github.com/user-attachments/assets/fac78d2f-51ec-4aec-b06a-45feee3bf25f" />
<img width="330" height="252" alt="Screenshot 2026-07-16 at 7 17 35 PM" src="https://github.com/user-attachments/assets/aad25623-3198-4a26-aa49-f9a6212d125e" />
# ☕ Coffee Shop Sales Analysis — Power BI Dashboard

An end-to-end sales analytics project built on transaction-level data from a multi-location coffee shop chain (Jan–Jun 2023). The project moves from raw relational data through SQL-based exploratory analysis to a fully interactive, three-page Power BI dashboard designed for business stakeholders.

---

## 📌 Project Overview

This project analyzes retail transaction data across three coffee shop locations in New York City — **Lower Manhattan**, **Hell's Kitchen**, and **Astoria** — to answer core business questions around revenue performance, product profitability, store performance, and customer purchasing patterns.

The deliverable is a Power BI report with three pages:

| Page | Focus |
|---|---|
| **Monthly Analysis** | Month-level KPIs, revenue trend, category/store breakdown, calendar heatmap, weekday vs. weekend split |
| **Overall Analysis** | Full-history product analytics — Pareto (80/20) analysis, price-vs-volume sensitivity, top/bottom performers |
| **Tooltip – Calendar Chart** | Custom report-page tooltip surfaced on hover, showing daily Sales, Orders, and Units Sold |

---

## 🗂️ Dataset

**Source file:** `Copy_of_Coffee_Shop_Sales.xlsx` (sheet: `Transactions`)
**Schema (also defined in `coffee.sql`):**

| Column | Type | Description |
|---|---|---|
| `transaction_id` | INT (PK) | Unique transaction identifier |
| `transaction_date` | DATE | Date of transaction |
| `transaction_time` | TIME | Time of transaction |
| `transaction_qty` | INT | Quantity of items in the transaction |
| `store_id` | INT | Store identifier |
| `store_location` | VARCHAR | Store name (Lower Manhattan, Hell's Kitchen, Astoria) |
| `product_id` | INT | Product identifier |
| `unit_price` | DECIMAL(6,2) | Price per unit |
| `product_category` | VARCHAR | High-level category (Coffee, Tea, Bakery, etc.) |
| `product_type` | VARCHAR | Product sub-type |
| `product_detail` | VARCHAR | Specific product name/size |

*Assumption: the dataset covers January 1 – June 30, 2023, based on the date range referenced in the dashboard (Month filter defaults to "Jun") and the "Category Revenue Trend (Jan-Jun)" visual named in the build guide.*

---

## 🛠️ Tools & Technologies

- **PostgreSQL** — data cleaning, type casting, and exploratory SQL analysis (`coffee.sql`)
- **Microsoft Power BI Desktop** — data modeling (DAX measures), visualization, and interactive report building
- **Excel** — raw data source

---

## 🧱 Data Preparation

1. Data was loaded into a PostgreSQL table (`coffee_shop_sales`) matching the schema above.
2. `transaction_date` was originally imported as `TEXT` and converted to a native `DATE` type:
   ```sql
   ALTER TABLE coffee_shop_sales
   ALTER COLUMN transaction_date TYPE DATE
   USING TO_DATE(transaction_date, 'YYYY-MM-DD');
   ```
3. Exploratory SQL analysis (see `coffee.sql`) was used to validate totals and prototype the logic later rebuilt as Power BI DAX measures.
4. In Power BI, a dedicated **Date Table** and the **Transactions** table were loaded, related on `transaction_date`, and used to drive all time-based visuals (Month slicer, calendar heatmap, monthly trend lines).

---

## 📊 Page 1: Monthly Analysis

Filtered by a **Month** slicer (defaulting to June in the reviewed screenshot).

**KPI Cards:**
- **Revenue** — 166.49K (▲ +6.2% | +9.8K vs. last month)
- **Total Orders** — 35K (▲ +5.4% | +1.8K vs. last month)
- **Total Units Sold** — 51K (▲ +5.6% | +2.7K vs. last month)

Each KPI card includes a sparkline showing the daily trend across the selected month.

**Supporting visuals:**
- **Revenue by Category** — horizontal bar ranking of all 9 product categories (Coffee, Tea, Bakery, Drinking Chocolate, Coffee Beans, Branded, Loose Tea, Flavours, Packaged Chocolate) with month-over-month % change per category. Coffee leads at 64.79K (+7.3%).
- **Revenue by Store** — horizontal bar comparing the three locations. Hell's Kitchen leads at 56.96K (+8.3%), followed by Astoria (55.08K, +5.1%) and Lower Manhattan (54.45K, +5.3%) — indicating a fairly even three-way split.
- **Daily Revenue Bar Chart** — daily revenue across the month against an average sales reference line (Avg. Sales: 5,549.53), useful for spotting above/below-average days.
- **Calendar Heatmap** — a full-month calendar grid; hovering a date surfaces the custom tooltip page (see below).
- **Peak Hour Heatmap** — hour-of-day (6:00–20:00) × day-of-week grid showing when each weekday sees its heaviest sales, useful for staffing decisions.
- **Weekday vs. Weekend Donut** — Weekday sales account for 72.97% of revenue vs. 27.03% for weekends, reflecting the likely commuter/office customer base.

---

## 📊 Page 2: Overall Analysis

Full Jan–Jun history, no month filter — designed to answer "what matters most across the whole period" rather than "what happened this month."

**KPI Cards:**
- **Price Volume Correlation** — **-0.68**, a moderately strong negative correlation between average price and units sold, indicating customers are price-sensitive: cheaper products sell in materially higher volume.
- **Total Products** — 80 unique products sold.
- **Avg Price** — 3.38 (average selling price across all products).
- **Multi-Item Revenue %** — 53.86% of revenue comes from transactions where more than one item was purchased.
- **Products Driving 80% Revenue** — 43 of 80 products, i.e., the classic 80/20 rule is *not* sharply pronounced here — a majority of the catalog (54%) is needed to reach 80% of revenue, meaning the product mix is relatively broad-based rather than dependent on a few hero SKUs.

**Supporting visuals:**
- **Pareto Chart (anchor visual)** — bars ranked by individual product revenue with a cumulative % line overlaid, crossing the 80% mark at the 43rd product.
- **Price vs. Volume Scatter** — average price (X) vs. total units sold (Y), bubble size = revenue, colored by category. Confirms the negative correlation: high-volume bubbles (Coffee, Tea) cluster at lower price points, while low-volume bubbles (Flavours, Loose Tea) sit at higher prices.
- **Top 5 Products** — led by "Sustainably Gro..." (grown coffee), Dark Chocolate Lg, Latte Rg, Cappuccino Lg, Morning Sunris...
- **Bottom 5 Products** — Lemon Grass, Guatemalan..., Spicy Eye O..., Earl Grey, Dark Chocol... — long-tail specialty items with minimal revenue contribution.

---

## 💬 Page 3: Tooltip – Calendar Chart

A dedicated **report-page tooltip** invoked when hovering a date on the Page 1 calendar heatmap. It displays, for the hovered date:

- **Sales** (e.g., 698.81k for the sampled date)
- **Orders** (e.g., 149K)
- **Units Sold** (e.g., 214K)
- A donut breaking down the relative share of Sales / Orders / Units
- A trend indicator (e.g., ▲ +31.3% | +166.5K vs. last month)

*Note: the figures shown in the tooltip screenshot (698.81k / 149K / 214K) are larger than any single day's realistic total for a 3-store shop and are more consistent with the tooltip rendering aggregate/whole-period placeholder values in the design-time preview rather than a true single-day figure — flagged here as an **Assumption/observation** rather than a confirmed data point.*

---

## 🔍 Key Business Insights

1. **Balanced store performance** — no single location dominates; Hell's Kitchen is the strongest performer but by a narrow margin, suggesting demand is broadly comparable across the three sites rather than concentrated in one flagship store.
2. **Coffee is the core category**, but Tea, Bakery, and Drinking Chocolate all contribute meaningfully — the business is not a single-category dependency.
3. **Customers are price-sensitive** (-0.68 correlation) — pricing strategy and promotions on higher-priced specialty items could unlock volume.
4. **Revenue is broad-based, not hit-driven** — 43 of 80 products are needed to reach 80% of revenue, so the long tail of the catalog still matters commercially.
5. **Multi-item transactions drive the majority of revenue** (53.86%) — upsell/bundle strategies (e.g., pastry + coffee) are already working and could be reinforced further.
6. **Weekday sales dominate** (73%) — consistent with an office/commuter customer base; weekend-specific promotions could help close the gap.
7. **Peak-hour patterns vary by day** — the hourly heatmap enables targeted staff scheduling rather than a flat staffing model.

---

## 📁 Repository Structure

```
├── README.md
├── Project_Methodology.md
├── coffee.sql                          # Schema + exploratory SQL analysis
├── Copy_of_Coffee_Shop_Sales.xlsx      # Raw transaction data
└── Page2_Layout_and_Build_Guide.pdf    # Power BI build/wireframe reference
```

---

## 🚀 How to Reproduce

1. Load `Copy_of_Coffee_Shop_Sales.xlsx` into PostgreSQL using the schema in `coffee.sql`.
2. Run the `ALTER TABLE` date-cast statement, then the Section A–E exploratory queries to validate totals.
3. Open Power BI Desktop, connect to the same source (SQL Server / Excel), and build a Date Table related to `transaction_date`.
4. Recreate the DAX measures and visuals described in `Project_Methodology.md`, following the page-by-page build steps.

---

## 👤 Author Notes

This project is presented as a portfolio piece demonstrating SQL-to-BI workflow: exploratory querying to validate business logic, followed by translating that logic into a production DAX/Power BI model with a polished, stakeholder-ready interface.
