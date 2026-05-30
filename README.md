# DataCo Global Supply Chain & Web Traffic Analysis

An end-to-end data analytics project combining operational supply chain data with customer web browsing behaviour across a global e-commerce platform, analysed in Python and visualised in Power BI.

---

## Business Question

_With 54.83% of all shipments arriving late and 18.71% of orders losing money, where exactly is this supply chain failing and does what customers browse online align with what actually gets ordered and fulfilled?_

---

## Datasets

| Dataset                        | Raw Records  | Cleaned Records | Description                                                      |
| ------------------------------ | ------------ | --------------- | ---------------------------------------------------------------- |
| `DataCoSupplyChainDataset.csv` | 180,519 rows | 180,519 rows    | Orders, shipments, profitability, customers across 164 countries |
| `tokenized_access_logs.csv`    | 469,977 rows | 466,728 rows    | Customer web browsing events across 6 departments                |

---

## Tools & Libraries

### Python

- Pandas: profiling, cleaning, feature engineering, EDA
- Matplotlib & Seaborn: data visualisation
- itertools & collections: co-browsing pair analysis

### Power BI

- Power Query: data type corrections, column engineering
- DAX: KPI measures
- Model View: many-to-many cross-dataset relationship

---

## Analytical Pipeline

### Supply Chain

| Notebook                          | Stage     | Key Actions                                                                                                                                |
| --------------------------------- | --------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `00_supply_chain_profiling.ipynb` | Profiling | Shape, dtypes, nulls, value distributions, date range, negative profit audit, late delivery flag validation                                |
| `01_supply_chain_cleaning.ipynb`  | Cleaning  | Dropped 9 PII and redundant columns, fixed date types, renamed 44 columns to snake_case, filled 3 null zipcodes, engineered 10 new columns |
| `02_supply_chain_eda.ipynb`       | EDA       | 5 sections: delivery performance, profitability, sales trends, customer analysis, shipping efficiency                                      |

### Web Traffic(Access_Logs)

| Notebook                         | Stage     | Key Actions                                                                                                                                                      |
| -------------------------------- | --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `03_access_logs_profiling.ipynb` | Profiling | Shape, dtypes, duplicate detection, date range, trailing whitespace found in Department column                                                                   |
| `04_access_logs_cleaning.ipynb`  | Cleaning  | Removed 3,249 duplicates, dropped URL column, stripped whitespace, validated Month column, renamed to snake_case, engineered 6 new columns including time_of_day |
| `05_access_logs_eda.ipynb`       | EDA       | 5 sections: traffic patterns, product analysis, temporal behaviour, user behaviour, cross-dataset connection                                                     |

---

## Data Quality Issues Resolved

### Supply_Chain

| Issue                          | Detail                                                                          | Resolution                |
| ------------------------------ | ------------------------------------------------------------------------------- | ------------------------- |
| PII columns                    | Customer Email, Password, First/Last Name, Street                               | Dropped                   |
| Redundant columns              | Product Description (100% null), Product Image (URLs), Order Zipcode (86% null) | Dropped                   |
| Analytically misleading column | `Late_delivery_risk` perfectly mirrors `Delivery Status` — not predictive       | Dropped                   |
| Date types                     | `order_date` and `shipping_date` stored as objects                              | Converted to datetime     |
| Null zipcodes                  | 3 missing customer zipcodes                                                     | Filled with column median |
| Column naming                  | Inconsistent casing, spaces, parentheses across 44 columns                      | Renamed to snake_case     |

### Web Traffic(Access Logs)

| Issue               | Detail                                                 | Resolution             |
| ------------------- | ------------------------------------------------------ | ---------------------- |
| Duplicate rows      | 3,249 identical records                                | Dropped                |
| Trailing whitespace | All 6 Department values had trailing spaces            | Stripped               |
| Redundant column    | URL encodes same info as Product, Category, Department | Dropped                |
| Redundant column    | Month derivable from Date with 0 mismatches            | Dropped and re-derived |

---

## Feature Engineering

### Supply Chain (10 new columns)

| Column                    | Description                                    |
| ------------------------- | ---------------------------------------------- |
| `shipping_delay_days`     | days_shipping_real − days_shipping_scheduled   |
| `shipping_delay_days_bin` | Arrived Early / On Time / Longer than Expected |
| `is_profitable`           | Boolean; True where benefit_per_order > 0      |
| `profit_tier`             | Loss / Low Profit / High Profit bins           |
| `order_year`              | Year from order_date                           |
| `order_month`             | Month name from order_date                     |
| `order_month_num`         | Month number for correct sorting               |
| `order_quarter`           | Q1–Q4 from order_date                          |
| `shipping_year`           | Year from shipping_date                        |
| `shipping_month`          | Month name from shipping_date                  |

### Access Logs (6 new columns)

| Column        | Description                                                 |
| ------------- | ----------------------------------------------------------- |
| `month`       | Month name from date                                        |
| `month_num`   | Month number for correct sorting                            |
| `day_of_week` | Day name from date                                          |
| `day_num`     | Day number for correct sorting                              |
| `week_num`    | ISO week number                                             |
| `time_of_day` | Morning / Afternoon / Evening / Night (ordered categorical) |

---

## Power BI Dashboard

### Data Model

A many-to-many relationship connects both datasets through a normalised `product_lower` column, enabling cross-dataset analysis across product and department dimensions.

### Page 1 — Supply Chain Performance

- KPIs: 181K Total Orders | $36.78M Total Sales | $3.97M Total Profit | 99K Late Deliveries | 19.37% Loss Rate
- Delivery status breakdown by volume and colour
- Late delivery rate by market and by shipping mode
- Profit tier breakdown by department
- Monthly sales trend 2015–2018 (4 year lines)

![dashboard](dashboard/dashboard_screenshots/dashboard_dataCo_pg1.png)

### Page 2 — Web Traffic Analysis

- KPIs: 467K Browsing Events | 3K Unique Visitors | 76 Unique Products | 139.74 Avg Views per IP
- Browsing volume by department
- Hourly traffic distribution sharp peak at 21:00
- Day of week and time of day patterns
- Top 10 most browsed products
- Monthly browsing by department

![dashboard](dashboard/dashboard_screenshots/dashboard_dataCo_pg2.png)

### Page 3 — Cross-Dataset Insights

- Browse volume vs order volume by department, side-by-side comparison
- Scatter plot: browse count vs average profit per product
- Combo chart: top 10 most browsed products vs their profitability
- Table: products browsed but not available in supply chain
- Order volume by supply chain department

![dashboard](dashboard/dashboard_screenshots/dashboard_dataCo_pg3.png)

---

## Key Findings

### 1. Over half of all shipments arrive late; First Class shipping mode is worth looking into

54.83% of all orders (98,977) carry a Late delivery status. Counterintuitively, First Class shipping has the highest late delivery rate at 95.32%, significantly above Standard Class at 38.07%. This suggests that expedited shipping modes are being systematically overloaded or misrouted; a critical operational failure that directly contradicts customer expectations when paying for faster delivery.

![image](images/keyfinding_1.png)

### 2. 18.71% of all orders actively lose money; The `Fan Shop` department is a major culprit

33,784 orders generated negative profit. The Fan Shop department drives the highest volume of loss-making orders across all markets, suggesting structural pricing, discounting, or return problems specific to that category.

![image](images/kf_2a.png)

![image](images/kf_2b.png)

### 3. Customers browse at night, peak traffic is at 21:00

Web traffic analysis across 466,728 browsing events shows a sharp and consistent peak at 21:00 across all departments. Evening (17:00–21:00) accounts for the largest time-of-day traffic segment. Marketing campaigns, flash sales, and inventory restocking should be timed to align with this behaviour pattern.

![image](images/kf_3.png)

### 4. Four products are browsed but not available in the supply chain

Of 76 unique products browsed, 4 appear in the access logs but have no corresponding supply chain record. Meaning customers are actively looking for products the business cannot fulfil. This represents direct, quantifiable demand leakage.

---

## Recommendations

### 1. Audit First Class shipping operations immediately

A 95.32% late delivery rate on the fastest and most expensive shipping mode is the most urgent operational failure in this dataset. The business should investigate whether First Class orders are being deprioritised in fulfilment, routed incorrectly, or experiencing last-mile failures — and implement SLA tracking per shipping mode before customer trust erodes further.

### 2. Restructure Fan Shop pricing and returns policy

The Fan Shop's disproportionate contribution to loss-making orders suggests either excessive discounting, high return rates, or below-cost pricing on key products. A product-level profitability audit of the Fan Shop catalogue, combined with discount rate controls, would directly reduce the 18.71% overall loss rate.

### 3. Time marketing and inventory to match the 21:00 browsing peak

With peak customer engagement consistently at 21:00, the business should schedule promotional emails, push notifications, and flash sales to land between 20:00 and 21:30. Inventory systems should be restocked and confirmed available by early evening to capture peak intent.

---

## Limitations

### 1. The two datasets do not share a common time window

The supply chain covers January 2015 – September 2017 while the access logs cover September 2017 – January 2018. The cross-dataset analysis connects them through product and department dimensions rather than time, meaning that browse behaviour and order behaviour cannot be directly compared within the same period.

### 3. IP addresses are not unique customer identifiers

The 3,340 unique IPs in the access logs may represent fewer unique customers, shared networks, VPNs, and dynamic IPs mean user behaviour analysis is approximate rather than exact.

---

## Conclusion

This analysis surfaces a supply chain operation under significant stress: more than half of all orders arrive late, nearly one in five loses money, and the most expensive shipping mode is sort of the least reliable. The web traffic layer adds a customer-facing dimension that reveals where demand exists and where the business is failing to capture it. Together, the two datasets tell a more complete story than either could alone which is the central analytical value of this project.

---

## Author

### Ojo Babatunde Samuel

Data Analyst | Agricultural Engineering Graduate
[GitHub](https://github.com/babatunde-dev-lab)
