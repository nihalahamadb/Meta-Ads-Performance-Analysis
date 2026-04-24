# 📊 Meta Ads Performance Analysis – Power BI Dashboard

## 📌 Project Overview

This project analyzes the performance of advertising campaigns running on **Facebook and Instagram (Meta Ads)**.
The dashboard provides insights into **reach, engagement, conversions, audience behavior, and budget utilization** to help marketing teams optimize their campaigns.

The analysis tracks the **entire marketing funnel** from **Impressions → Clicks → Engagement → Purchases**, enabling data-driven decisions for campaign optimization.

---

## 🎯 Business Objective

The goal of this project is to build a **Power BI dashboard** that helps marketing teams:

- Identify the **most effective advertising platform** (Facebook vs Instagram)
- Track **campaign ROI and engagement**
- Analyze **audience demographics and behavior**
- Optimize **budget allocation and ad strategies**

---

## 📂 Dataset Overview

The dataset simulates **Meta advertising platform data** and contains information about campaigns, ads, user demographics, and engagement events.

### Tables Used

| Table | Description |
|-------|-------------|
| **ad_events** | Stores user interactions such as impressions, clicks, shares, comments, and purchases |
| **ads** | Contains ad details including platform, ad type, and targeting criteria |
| **campaigns** | Includes campaign metadata such as budget, start date, and end date |
| **users** | Stores demographic information like gender, age, country, and interests |

### Data Model – Star Schema

```
        campaigns
            |
ads ---- ad_events ---- users
```

- **Fact Table:** ad_events
- **Dimension Tables:** ads, campaigns, users

---

## 📊 Key Performance Indicators (KPIs)

| KPI | Description |
|-----|-------------|
| **Impressions** | Number of times ads were displayed |
| **Clicks** | Number of user clicks on ads |
| **Shares** | Number of times ads were shared |
| **Comments** | User comments on ads |
| **Purchases** | Conversions after seeing ads |
| **Engagements** | Clicks + Shares + Comments |
| **CTR (Click Through Rate)** | Clicks ÷ Impressions |
| **Engagement Rate** | Engagements ÷ Impressions |
| **Conversion Rate** | Purchases ÷ Clicks |
| **Purchase Rate** | Purchases ÷ Impressions |
| **Total Budget** | Total campaign budget |
| **Avg Budget per Campaign** | Budget distribution per campaign |

---

## 📈 Dashboard Visualizations

### 1️⃣ Target Gender – Donut Chart
Shows performance by **target gender** to identify which audience group drives the most engagement.

### 2️⃣ Target Age Group – Bar Chart
Analyzes **engagement across age groups** to identify the most responsive audience.

### 3️⃣ Country – Map Visualization
Displays geographic distribution of ad engagement.

### 4️⃣ Calendar Heat Map
Shows monthly activity trends and identifies **peak campaign days**.

### 5️⃣ Weekly Trend – Stacked Column Chart
Compares **ad type performance across weeks**.

### 6️⃣ Hourly Trend – Area Chart
Analyzes user activity by **hour of the day**.

### 7️⃣ Ad Type – Matrix
Compares performance across **ad formats and platforms**.

---

## 📊 Key Insights

### 📌 Campaign Performance

| Metric | Value |
|--------|-------|
| Impressions | 216K |
| Clicks | 25.4K |
| Engagements | 29K |
| Purchases | 1.3K |
| CTR | 11.76% |

> High CTR indicates strong ad engagement, but the **purchase rate is relatively low**, suggesting room for conversion optimization.

### 👥 Audience Insights

- **Females:** 43% engagement
- **Males:** 22% engagement
- **Other/Unknown:** 35%
- The **18–30 age group** shows the highest engagement levels.

### 🌍 Geographic Insights

Top engaging countries: **India, USA, Brazil, Germany, UK**

> India and Brazil generate high engagement, while Germany and the UK may offer stronger purchasing potential.

### ⏰ Time-Based Insights

- Peak engagement: **afternoon and evening hours (15:00–20:00)**
- Lowest engagement: **early morning hours**

### 🎥 Ad Format Performance

| Ad Type | Performance |
|---------|-------------|
| Video | ✅ Best performing format |
| Stories | ✅ High impressions and engagement |
| Carousel | 🔶 Moderate performance |
| Image | 🔶 Slightly lower conversions |

> **Video ads achieve the highest CTR and conversion rate.**

---

## 🚀 Recommendations

1. Improve **landing pages and conversion strategy** to increase purchases.
2. Focus targeting on **Females aged 18–30**.
3. Allocate more budget to **Video and Story ads**.
4. Schedule campaigns during **afternoon and evening hours**.
5. Optimize campaigns by **geography and audience segments**.

---

## 🛠 Tools & Technologies

- **Power BI** – Dashboard & Visualizations
- **Power Query** – Data Transformation
- **DAX** – Calculated Measures & KPIs
- **Data Modeling** – Star Schema Design

---

## 👨‍💻 How to Use

1. Clone or download this repository.
2. Open `Meta_Ads_Performance.pbix` using **Power BI Desktop**.
3. Refresh the dataset if required.
4. Explore the dashboard using slicers and filters.

# Meta-Ads-Performance-Analysis
