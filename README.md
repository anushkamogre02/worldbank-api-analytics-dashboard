# 🌍 World Bank Global Indicators Dashboard
### Python | Power BI | REST API | Pandas | DAX | Data Analytics

---

## 📌 Project Overview

An end-to-end data analytics project that connects to the **World Bank Open Data API** to fetch, clean, and analyze **26 global development indicators** across **200+ countries** from **2016 to 2024**.

The project consists of two parts:
- A **Python data pipeline** that extracts and processes raw API data into clean structured datasets
- An **interactive Power BI dashboard** that answers 9 real-world business questions on global health, economic growth, poverty reduction, and technology adoption

---

## 📊 Dashboard Preview

![Global Indicators Dashboard](dashboard_screenshot.png)

---

## 🎯 Business Questions Answered

### 1. Understand the Overall Economic and Social Landscape
To establish a baseline understanding of the countries being analyzed, the dashboard tracks key average economic and development metrics including:
- Average GDP per capita — a sense of individual economic well-being
- Average trade value — how active countries are in international markets
- Health spending as a % of GDP — national health investment priorities
- Average GDP growth rate — overall economic momentum
- Proportion of land classified as forest — land use and natural resource context

### 2. Compare Health Spending Patterns Across Regions
Health expenditure is a key factor in understanding how governments prioritize public health. This analysis compares average health spending as a % of GDP across different world regions to identify which regions invest more or less in health relative to their economies — highlighting regional disparities and broader differences in health outcomes.

### 3. Analyze Trends in Key Socio-Economic Indicators Over Time
This analysis tracks how critical indicators — such as forest area, mobile subscriptions, internet usage, renewable energy consumption, and unemployment — have changed over time. The goal is to understand whether countries are moving in positive or negative directions in their development pathways.

### 4. Evaluate the Impact of Internet Access on Immunization Awareness
This question investigates whether increased internet access has contributed to better public health outcomes — specifically immunization rates. A positive relationship between internet penetration and immunization rates would suggest that digital connectivity is improving health information access and public engagement.

### 5. Assess the Role of Internet Access in Reducing Unemployment
This analysis explores the potential economic impact of internet expansion. Specifically, has expanding internet penetration helped reduce unemployment levels? This sheds light on whether digital inclusion translates into better labor market outcomes through access to job opportunities, skills, or entrepreneurship.

### 6. Identify Underperforming Countries in Poverty Reduction Efforts
To identify where development interventions are most urgently needed, this analysis pinpoints the **bottom 10 countries** that have shown the least progress in reducing poverty over time — enabling policymakers, NGOs, and donors to focus resources where they are needed most.

### 7. Identify Top-Performing Countries in Poverty Reduction Efforts
On the flip side, this analysis highlights the **top 10 countries** that have made the most progress in poverty reduction. Understanding the characteristics and policies of these high-performing countries can provide valuable lessons for others.

### 8. Examine Interrelationships Among Health Indicators
To improve health outcomes, it is crucial to understand how different health indicators relate to each other. This analysis explores correlations between health expenditure, life expectancy, immunization rates, child mortality, and disease burden — identifying strong and weak relationships to shape integrated health strategies.

### 9. Investigate the Relationship Between Government Health Spending and Life Expectancy
This analysis explores whether increased investment in health expenditure is actually driving improvements in life expectancy. A trend line is used to visualize whether a clear relationship exists — and whether boosting spending is an effective lever for improving population health or if other factors need to be addressed alongside it.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| Python 3.x | Data extraction and transformation |
| World Bank REST API | Live global data source |
| Pandas | Data cleaning, merging, reshaping |
| Seaborn & Matplotlib | Python visualizations (heatmap, scatter) |
| Power BI Desktop | Interactive dashboard and DAX measures |
| VS Code | Development environment |

---

## 📁 Project Structure

```
worldbank-api-analytics-dashboard/
│
├── World_Bank_Api_Code.ipynb     ← Main Python notebook (run this first)
├── Global_Indicators.pbix        ← Power BI dashboard file
├── dashboard_screenshot.png      ← Dashboard preview
├── README.md                     ← Project documentation
│
└── data/
    ├── economic.csv              ← GDP growth, GDP per capita
    ├── labour_market.csv         ← Unemployment, youth unemployment
    ├── trade.csv                 ← Exports and imports
    ├── poverty.csv               ← Poverty headcount, Gini index
    ├── environment.csv           ← Renewable energy, forest area
    ├── health.csv                ← Life expectancy, immunization, mortality
    └── technology.csv            ← Internet users, mobile subscriptions
```

---

## 🔄 How to Use This Project

### Prerequisites

Make sure you have the following installed:

```bash
pip install pandas numpy requests seaborn matplotlib
```

---

### Step 1 — Download or Clone This Repository

```bash
git clone https://github.com/yourusername/worldbank-api-analytics-dashboard
cd worldbank-api-analytics-dashboard
```

---

### Step 2 — Run the Python Notebook

Open `World_Bank_Api_Code.ipynb` in VS Code or Jupyter and run all cells.

The notebook will:
1. Connect to the World Bank API
2. Fetch data for 200+ countries across 26 indicators
3. Clean and merge datasets with country metadata (region, income level)
4. Remove regional aggregates — keeping only real country-level data
5. Generate a correlation heatmap saved as PNG
6. Export 7 clean CSV files to your project folder

> ⏱️ **Note:** The data fetching step takes approximately 25–35 minutes due to the volume of API calls.

---

### Step 3 — Open Power BI Dashboard

Open `Global_Indicators.pbix` in Power BI Desktop.

---

### Step 4 — Refresh the Dashboard

Click the **Refresh** button in Power BI Desktop.

Power BI reads the updated CSV files and displays the latest values automatically — no manual data entry needed.

> To get updated data in future years: re-run the Python notebook, then click Refresh in Power BI. The dashboard updates with the latest World Bank data automatically.

---

## 📈 Data Pipeline Architecture

```
World Bank Open Data API
          ↓
Python Notebook (VS Code)
  → Fetches JSON responses for 26 indicators
  → Flattens nested JSON using pd.json_normalize()
  → Merges with country metadata (region, income level)
  → Removes regional aggregates
  → Exports 7 structured CSV files
          ↓
Power BI Desktop
  → Reads CSV files as data source
  → 8 DAX measures for precise KPI calculations
  → Interactive slicers (Year, Region)
  → Python-powered visuals (heatmap + regression scatter)
  → Tooltip page with business context
          ↓
Interactive Dashboard (9 business questions answered)
```

---

## 📌 Indicators Used

### Economic Activity
- GDP growth (annual %)
- GDP per capita (current US$)

### Labour Market
- Unemployment, total (% of labor force)
- Youth unemployment (ages 15–24)
- Labour force, total

### Trade & Globalization
- Exports of goods and services (current US$)
- Imports of goods and services (current US$)

### Poverty & Inequality
- Poverty headcount ratio (% of population)
- Gini index (income inequality)

### Environment
- Renewable energy consumption (%)
- Forest area (% of land area)

### Health
- Life expectancy at birth
- Infant mortality rate
- Access to basic drinking water (%)
- Current health expenditure (% of GDP)
- Immunization DPT (% of children 12–23 months)
- Immunization measles (% of children 12–23 months)
- Lifetime risk of maternal death (%)
- Deaths from communicable diseases (%)
- Tuberculosis incidence (per 100,000 people)
- Births attended by skilled health staff (%)
- Maternal mortality ratio
- Population ages 65 and above (%)
- HIV incidence rate

### Technology
- Internet users (% of population)
- Mobile cellular subscriptions (per 100 people)

---

## 💡 Key Insights

- **Health expenditure vs life expectancy** shows only a weak correlation — spending more on healthcare does not guarantee longer lives. How money is spent matters more than how much.
- **Internet penetration** grew significantly from 2016 to 2024 globally, but immunization rates remained relatively flat — suggesting digital access alone does not drive health awareness.
- **Sub-Saharan Africa** consistently shows the lowest health expenditure and life expectancy across all years analyzed.
- **Europe & Central Asia** achieves the highest life expectancy with moderate health spending — demonstrating that healthcare efficiency matters more than raw expenditure.
- **Poverty data** had significant coverage gaps — reflecting that many low-income countries lack the infrastructure to measure poverty consistently each year.

---

## 🗂️ DAX Measures (Power BI)

Eight custom DAX measures were created to accurately filter and aggregate values from long-format datasets:

```
Avg GDP per Capita
Avg Trade Value
Avg Health Expenditure
Avg GDP Growth Rate
Avg Forest Area
Avg Internet Users
Avg Unemployment
Poverty Reduction Score
```

---

## 🌐 Data Source

**World Bank Open Data API**
- Publicly available — no authentication required
- Updated annually
- Covers 200+ countries and territories

API Base URL:
```
https://api.worldbank.org/v2/
```

---

## 📝 Important Notes

- Data is fetched for years 2016 onwards
- Regional aggregates such as "Sub-Saharan Africa" and "World" are removed during cleaning to ensure only real country-level data is used
- The correlation heatmap and regression scatter plot are embedded as Python visuals directly inside the Power BI dashboard
- World Bank API data is updated annually — re-run the notebook each year to fetch the latest values and refresh the dashboard


