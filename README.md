# Fashion Campus E-commerce Analytics

A Business Data Analytics project analyzing sales performance, product trends, customer value, retention, and platform engagement for Fashion Campus, an Indonesian fashion e-commerce business.

The project uses Python, SQL, BigQuery, and Power BI to transform raw e-commerce data into business insights that support data-driven decision-making.

## 1. Business Context

Fashion Campus is an Indonesian fashion e-commerce business serving young urban consumers.

As the business expands, understanding sales growth alone is not sufficient. The company also needs to understand what drives its sales, which products and customer segments contribute the most value, whether customers return to purchase, and how users interact with the platform.

This project analyzes customer, product, transaction, and clickstream data to address four key business areas:

- **Sales Performance:** How are sales, orders, and customer activity changing over time?
- **Product Performance:** Which product categories and products contribute most to sales?
- **Customer Value:** Which customer segments generate the most revenue, and how well does the business retain its customers?
- **Channel Performance:** How is traffic distributed across Mobile and Web, how do users interact with each platform, and how do promotional and payment patterns change?

> **Scope limitation:** The dataset does not contain sufficient product cost information to calculate COGS, gross profit, or profit margin. Therefore, profitability analysis is outside the scope of this project.

## 2. Project Objectives

The project aims to:

1. Evaluate overall sales performance and purchasing trends.
2. Identify high-performing product categories and products.
3. Analyze customer purchasing behavior and monetary contribution.
4. Segment customers using RFM analysis.
5. Measure repeat-purchase behavior and cohort retention.
6. Compare traffic distribution and engagement patterns across Mobile and Web.
7. Examine promotional usage and payment performance.
8. Translate analytical findings into actionable business recommendations.

## 3. Business Questions

### 3.1 Executive Overview

- How have sales, orders, and units sold evolved over time?
- How has the active customer base changed?
- Is sales growth primarily associated with customer growth or purchasing behavior?
- How are sales distributed across customer devices and geographic locations?
- Which product categories contribute most to overall sales?

### 3.2 Product Performance

- Which product categories generate the highest gross item sales?
- How have category sales changed over time?
- Which individual products are the top revenue contributors?
- How do product sales volume and revenue relate to each other?
- How is sales contribution distributed across product gender groups and categories?
- Is revenue concentrated in a small number of products or distributed across a wider product portfolio?

### 3.3 Customer Value

- How many active, new, and repeat customers does the business have?
- How does the repeat purchase rate change over time?
- Which RFM segments contribute the most customers and revenue?
- Which customer segments generate the highest revenue per customer?
- How does customer retention differ across acquisition cohorts?
- Which customer segments represent potential re-engagement opportunities?
- How does customer revenue contribution vary by age group and gender?

### 3.4 Channel Performance

- How is traffic distributed between Mobile and Web?
- How have sessions and user interactions changed over time?
- Does engagement intensity differ between Mobile and Web?
- How have promotional usage and discount depth evolved?
- What is the overall payment success rate?
- Do payment failure rates differ substantially across payment methods?

## 4. Dataset

The project uses the **Fashion Campus** dataset from Kaggle, which contains multiple data sources describing the e-commerce business.

| Dataset | Description | Analytical Use |
|---|---|---|
| Customer | Customer attributes and demographic information | Customer profiling and segmentation |
| Product | Product attributes and categories | Product performance analysis |
| Transaction | Order and product-level transaction records | Sales and purchasing analysis |
| Clickstream | User interaction events and sessions | Platform traffic and engagement analysis |

**Dataset source:** [Kaggle – Fashion Campus](https://www.kaggle.com/datasets/latifahhukma/fashion-campus)

### Data Quality Assessment

The raw datasets were examined for:

- Table structure and data grain
- Data types and date formats
- Missing and duplicate records
- Invalid or inconsistent values
- Category inconsistencies
- Numerical anomalies
- Primary and foreign key consistency
- Relationships between datasets

Data quality issues were assessed and addressed where appropriate before the data was used for analysis.

## 5. Tech Stack

| Tool | Purpose |
|---|---|
| Python | Data profiling, quality assessment, and data preparation |
| Pandas / NumPy | Data manipulation and validation |
| Matplotlib / Seaborn | Exploratory data analysis and visualization |
| SQL | Data transformation and analytical queries |
| Google BigQuery | Cloud data storage and analytical data processing |
| Power BI | Data modeling, DAX measures, and interactive dashboards |
| Git / GitHub | Version control and project documentation |
| VS Code | Development environment |

## 6. Data Pipeline

The project follows a layered data workflow to organize raw data, data preparation, and business-level analytical tables.

```text
Fashion Campus Dataset
        |
        v
Raw CSV Files
        |
        v
Python Data Profiling & Quality Assessment
        |
        v
BigQuery Bronze Layer
        |
        v
Data Cleaning & Transformation
        |
        v
BigQuery Silver Layer
        |
        v
Business Data Modeling
        |
        v
BigQuery Gold Layer
        |
        v
Power BI Data Model & DAX Measures
        |
        v
Interactive Dashboard
        |
        v
Business Insights & Recommendations
```

The Bronze, Silver, and Gold layers separate raw data, prepared data, and business-oriented analytical tables.

The Gold layer provides the analytical foundation for Power BI reporting.

## 7. Data Model

The analytical model is designed around customer, product, date, transaction, and clickstream entities.

### Dimension Tables

| Table | Description |
|---|---|
| `dim_customer` | Customer attributes and demographic information |
| `dim_product` | Product attributes, categories, and product classifications |
| `dim_date` | Date dimension for time-based analysis |

### Fact Tables

| Table | Grain / Description | Analytical Use |
|---|---|---|
| `fact_order` | One row per booking | Order-level sales and payment analysis |
| `fact_order_item` | One row per product line within a booking | Product sales and quantity analysis |
| `fact_clickstream` | One row per interaction event | Session and platform engagement analysis |
| `fact_cohort` | Customer cohort retention records | Cohort-based retention analysis |

### Key Modeling Considerations

- `fact_order` and `fact_order_item` operate at different levels of granularity. Order-level sales and item-level sales are therefore analyzed separately.
- Customer purchasing behavior is analyzed using successful orders.
- Clickstream analysis focuses on session and event-level behavior across Mobile and Web.
- Clickstream records do not contain a customer identifier that supports direct customer-level attribution. Therefore, individual customer journeys are outside the current analytical scope.
- Product and transaction analysis uses the appropriate fact table to avoid double-counting.

## 8. Analytical Framework

The analysis is organized around four key business areas:

### 8.1 Executive Overview

Analyzes overall business performance through sales trends, customer growth, purchasing activity, and revenue distribution by device, location, and product category.

### 8.2 Product Performance

Evaluates product and category performance by sales contribution, sales trends, product volume, and revenue concentration across the product portfolio.

### 8.3 Customer Value

Examines customer purchasing behavior, RFM segmentation, revenue contribution, repeat purchases, and cohort retention to identify high-value and at-risk customer groups.

RFM analysis uses Recency, Frequency, and Monetary values to classify customers based on their purchasing behavior.

### 8.4 Channel Performance

Analyzes traffic distribution and user engagement across Mobile and Web, alongside promotional usage, discount depth, and payment performance.

> **Channel scope:** Mobile and Web represent access platforms, not marketing acquisition channels.

## 9. Power BI Dashboard

The project includes four interactive analytical pages
developed using Power BI.

### Dashboard Preview

#### 1. Table Of Contents
![Table Of Contents](docs/images/table_of_contents.png)

#### 2. Executive Overview
![Executive Overview](docs/images/executive_overview.png)

#### 3. Product Performance
![Product Performance](docs/images/product_performance.png)

#### 4. Customer Analysis
![Customer Analysis](docs/images/customer_analysis.png)

#### 5. Channel Performance
![Channel Performance](docs/images/channel_performance.png)

#### 6. Business Glossary
![Business Glossary](docs/images/business_glossary.png)

### Download Power BI Report

For a deeper exploration of the data model, DAX measures,
and interactive features, download the complete PBIX file:

[Download Fashion Campus Analytics (.pbix)](https://drive.google.com/file/d/12hsSwaU-EjW8Mq8YyvlfFHLnggMLEwT4/view?usp=sharing)

*Note: The PBIX file is approximately 795 MB and requires
Power BI Desktop to open.*

## 10. Key Insights

The analysis highlights several important business patterns:

### Executive Overview

- Sales increased by approximately 45% year over year, accompanied by growth in orders, units sold, and active customers.
- AOV remained broadly stable, suggesting that sales growth was more closely associated with purchasing activity than larger average order values.
- Existing customers represented a substantial part of the customer base, while new customer growth remained an important area to monitor.
- Sales were concentrated in Android devices, Jakarta Raya, and the leading product categories.

### Product Performance

- Apparel was the largest sales contributor, followed by Accessories and Footwear.
- The leading product categories accounted for approximately 95% of gross item sales.
- Accessories had a strong presence among the top 10 products, despite Apparel leading overall category sales.
- Sales growth was largely associated with higher units sold, while the active product range and average sales per unit remained relatively stable.
- Product-level revenue was distributed across a large portfolio, with the top 10 products contributing only a small share of total gross item sales.

### Customer Value

- Champions represented a smaller share of customers but contributed a disproportionately large share of revenue.
- At Risk and Hibernating customers represented a substantial portion of the customer base while contributing a relatively small share of revenue.
- Repeat Purchase Rate reached 77%, indicating a strong repeat-purchase base.
- Cohort retention analysis showed differences in retention patterns across acquisition periods, with early retention being an important factor in long-term customer activity.

### Channel Performance

- Sessions increased by approximately 46% year over year, with Mobile accounting for nearly 90% of total sessions.
- Average Events per Session was similar across Mobile and Web, indicating broadly comparable interaction intensity.
- Payment Success Rate remained relatively stable, while Failed Bookings increased alongside transaction activity.
- Promotional usage and discount depth declined over time, even as traffic increased.
- Payment failure rates were closely clustered across payment methods, with no substantial difference between individual methods.

## 11. Business Recommendations

Based on the analytical findings, the project identifies several areas for further business consideration:

- **Sales Growth:** Continue monitoring order volume, customer activity, and AOV to understand the sustainability of sales growth.
- **Product Portfolio:** Maintain the leading categories while monitoring revenue concentration and developing opportunities across other product categories.
- **Customer Retention:** Prioritize high-value customer retention and develop targeted re-engagement strategies for At Risk and Hibernating customers.
- **Customer Development:** Focus on converting new and recent customers into repeat purchasers.
- **Platform Experience:** Prioritize Mobile experience improvements given its dominant share of platform traffic.
- **Promotional Strategy:** Monitor promotional usage and discount depth alongside sales trends to evaluate the role of discounts in business performance.
- **Payment Performance:** Monitor failed bookings and payment failure rates as transaction volume grows.

These recommendations provide a starting point for further business analysis rather than a substitute for deeper operational investigation.

## 12. Data Limitations

Several limitations should be considered when interpreting the results:

- The dataset does not contain sufficient cost information to calculate product profitability or profit margins.
- Marketing acquisition source information is not available for a complete Organic, Paid, Social, or Referral channel analysis.
- Clickstream data does not support direct customer-level attribution or a fully linked individual customer journey.
- Session-level activity and order-level transactions have different grains and should not be treated as directly interchangeable.
- Customer demographic fields, particularly age, contain questionable values and should be interpreted with caution.
- The dataset ends in July 2022, so July 2022 should not be interpreted as a complete subsequent-year comparison period without checking data completeness.

## 13. Project Structure

```text
fashion-campus-ecommerce-analytics/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│
├── sql/
│
├── src/
│
├── powerbi/
│
├── docs/
│
├── .gitignore
├── requirements.txt
├── README.md
└── LICENSE
```

The repository structure organizes raw and processed data, Python scripts, SQL transformations, Power BI deliverables, and project documentation.

## 14. Project Status

**Status: Dashboard development completed; documentation and portfolio refinement in progress.**

The project has completed its core data analysis and four-page Power BI dashboard.

Further work focuses on refining business insights, documenting analytical decisions, and preparing the final portfolio presentation.
