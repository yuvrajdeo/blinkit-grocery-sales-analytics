# Blinkit Grocery Sales & Outlet Performance Analysis

## Dashboard Previews

### Power BI Dashboard
<img width="692" height="371" alt="powerbi dashboard" src="https://github.com/user-attachments/assets/114843c5-c2ef-48f5-acb5-f1e19a58ea21" />


### Excel Dashboard
<img width="724" height="406" alt="excel dashboard" src="https://github.com/user-attachments/assets/7b91d8d2-de34-42c8-88a2-1794e88f7251" />


## Project Overview
An end-to-end Data Analytics project analyzing **Blinkit grocery sales, product categories, fat content preferences, outlet performance, and customer ratings** across **8,523 items** using **Python, SQL Server (T-SQL), Excel, and Power BI**.

## Tech Stack
- **Python (Pandas, NumPy, Matplotlib, Seaborn):** Data inspection, cleaning (`Item Fat Content` standardization), and exploratory visual analysis (`blinkitpython.html`).
- **SQL Server (T-SQL):** Data standardization (`UPDATE ... CASE`), KPI aggregations, `PIVOT` with `ISNULL`, and window functions (`SUM(SUM()) OVER()`) (`blinkit_sql.sql`).
- **Power BI Desktop:** Interactive executive dashboard with custom KPI cards, slicers, and outlet performance table (`blinkit_project.pbix`).
- **Microsoft Excel:** Companion interactive dashboard with pivot charts and slicers (`BlinkIT DASHBOARD.xlsx`).

## Repository Files
- `blinkit_data.csv` — Dataset (`8,523` rows × `12` columns)
- `blinkitpython.html` — Exported Jupyter Notebook with Python cleaning & EDA visuals
- `blinkit_sql.sql` — SQL Server queries covering KPIs and outlet/category breakdowns (A–H)
- `Query Doc (1).docx` — Documented SQL queries with output screenshots
- `blinkit_project.pbix` — Interactive Power BI dashboard
- `BlinkIT DASHBOARD.xlsx` — Interactive Excel dashboard
- `Blinkit Analysis (1).pptx` — Project presentation deck
- `blinkit_powerbi_preview.png` & `blinkit_excel_preview.png` — Dashboard previews

## Key KPIs
- **Total Sales:** `$1.20M` (`$1,201,681` exact in Python)
- **Average Sales per Item:** `$141` in Python/Power BI/Excel (`$140` truncated via `CAST AS INT` in SQL)
- **No. of Items:** `8,523`
- **Average Rating:** `3.97` in Excel, `3.9` in Power BI, `4.0` in SQL (`DECIMAL(10,1)`)

## Key Insights
- **Fat Content Split:** **Low Fat** items drive **$776,319.68 (64.6%)** of total sales vs **$425,361.80 (35.4%)** for **Regular**.
- **Top Item Categories:** `Fruits and Vegetables` (**$178,124.08**), `Snack Foods` (**$175,433.92**), `Household` (**$135,976.53**), `Frozen Foods` (**$118,558.88**), and `Dairy` (**$101,276.46**). Lowest is `Seafood` (**$9,077.87**).
- **Outlet Location Tiers:** **Tier 3** leads with **$472,133.03**, followed by **Tier 2** (**$393,150.64**) and **Tier 1** (**$336,397.81**).
- **Outlet Size Share:** **Medium** **$507,895.73 (42.27%)**, **Small** **$444,794.17 (37.01%)**, **High** **$248,991.58 (20.72%)**.
- **Establishment Year Trend:** Peak sales come from **1998** outlets (**$204,522.26**); lowest from **2011** (**$78,131.56**).

### Outlet Type Performance
| Outlet Type | Total Sales | No. of Items | Avg Sales | Avg Rating | Item Visibility |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Supermarket Type1 | $787,549.89 | 5,577 | $141 | 3.96 | 0.06 |
| Grocery Store | $151,939.15 | 1,083 | $140 | 3.99 | 0.10 |
| Supermarket Type2 | $131,477.77 | 928 | $142 | 3.97 | 0.06 |
| Supermarket Type3 | $130,714.67 | 935 | $140 | 3.95 | 0.06 |

### Fat Content by Outlet Location (SQL `PIVOT`)
| Outlet Location | Low Fat Sales | Regular Sales |
| :--- | :---: | :---: |
| Tier 1 | $215,047.91 | $121,349.90 |
| Tier 2 | $254,464.77 | $138,685.87 |
| Tier 3 | $306,806.99 | $165,326.03 |

## Data Cleaning Steps
Standardized inconsistent `Item Fat Content` labels in both Python (`.replace()`) and SQL Server (`UPDATE ... CASE`):
- `'LF'`, `'low fat'` → `'Low Fat'`
- `'reg'` → `'Regular'`
