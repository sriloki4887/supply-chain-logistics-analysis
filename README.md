# supply-chain-logistics-analysis
End-to-end supply chain and logistics analysis using Python, SQL and interactive visualisations.
# Supply Chain & Logistics Analytics

## Project Overview

This project analyses supply chain and logistics data to understand sales performance, shipping operations and delivery risks.

The objective is to identify business trends, measure operational performance and provide data-driven recommendations.

## Dataset Overview

- Dataset: DataCo Smart Supply Chain
- Original records: 180,519
- Original columns: 53
- Cleaned columns: 45
- Unique orders: 65,752

Customer personal information and the original raw dataset are not included in this repository.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- SQL
- SQLite
- Google Colab

## Project Workflow

1. Data loading and exploration
2. Data quality assessment
3. Data cleaning and preparation
4. Exploratory data analysis
5. Delivery performance analysis
6. Sales and profitability analysis
7. KPI calculations
8. Monthly and yearly sales trends
9. SQL business analysis
10. Business insights and recommendations
11. Interactive dashboard development

## Key Performance Indicators

| KPI | Result |
|---|---:|
| Total unique orders | 65,752 |
| Total sales | 36,784,735.01 |
| Average order value | 559.45 |
| Orders flagged with late-delivery risk | 36,048 |
| Late-delivery risk percentage | 54.82% |

*Sales values are reported in the dataset's currency.*

## Key Business Findings

### 1. Product Category Performance

The top five categories by sales were:

| Category | Sales |
|---|---:|
| Fishing | 6,929,653.69 |
| Cleats | 4,431,942.78 |
| Camping & Hiking | 4,118,425.57 |
| Cardio Equipment | 3,694,843.20 |
| Women's Apparel | 3,147,800.00 |

Fishing was the highest-selling category in the analysis.

### 2. Shipping Mode Performance

| Shipping Mode | Late-Delivery Risk |
|---|---:|
| First Class | 95.27% |
| Second Class | 76.72% |
| Same Day | 46.15% |
| Standard Class | 38.13% |

First Class had the highest late-delivery risk percentage, while Standard Class had the lowest.

### 3. Regional Delivery Risk

The five highest-risk regions in the analysis were:

| Region | Late-Delivery Risk |
|---|---:|
| Central Africa | 57.55% |
| East Africa | 56.77% |
| South of USA | 55.99% |
| West Asia | 55.98% |
| Eastern Europe | 55.96% |

Central Africa had the highest risk percentage among these regions.

### 4. Yearly Sales Performance

| Year | Sales |
|---|---:|
| 2015 | 12,340,831.43 |
| 2016 | 12,303,817.32 |
| 2017 | 11,808,436.14 |
| 2018 | 331,650.12 |

The recorded 2018 sales were considerably lower. Further validation of the date coverage is required before drawing conclusions about this change.

## Business Recommendations

1. Investigate First Class shipping operations and carrier performance.
2. Review delivery processes in regions with higher late-delivery risk.
3. Monitor inventory and availability for the highest-selling product categories.
4. Establish regular delivery-risk monitoring and reporting.
5. Validate incomplete or unusual yearly sales trends before forecasting.

## Interactive Dashboard

The project includes an interactive Plotly dashboard with:

- Top product categories by sales
- Orders by shipping mode
- Regional late-delivery risk

## Project Files

- `Supply_Chain_Logistics_Analysis.ipynb` – Complete Python analysis.
- `Supply_Chain_Interactive_Dashboard.html` – Interactive dashboard.
- `README.md` – Project documentation and business findings.

## Skills Demonstrated

- Data cleaning and preprocessing
- Exploratory data analysis
- KPI development
- Data visualisation
- Python and SQL analysis
- Business interpretation
- Data-driven recommendations

## Author

Data Analytics Portfolio Project

## Dashboard Screenshots

### 1. Shipping Performance
![Shipping Performance](shipping-performance.png)

### 2. Delivery Status
![Delivery Status](delivery-status.png)

### 3. Product Category Sales
![Category Sales](category-sales.png)

### 4. Regional Delivery Risk
![Regional Delivery Risk](regional-delivery-risk.png)
**
