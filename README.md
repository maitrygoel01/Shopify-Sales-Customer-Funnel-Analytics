# 🛍️ Shopify Sales & Customer Funnel Analytics Dashboard

## 📌 Project Overview

The **Shopify Sales & Customer Funnel Analytics Dashboard** is an end-to-end Power BI solution designed to analyze e-commerce sales performance, customer purchasing behavior, retention metrics, product performance, regional revenue distribution, and transaction-level sales activity.

The dashboard provides a comprehensive view of the customer journey—from acquisition to repeat purchases—while helping business stakeholders monitor revenue growth, customer loyalty, payment preferences, and product profitability.

By transforming raw Shopify transaction data into actionable business insights, this solution empowers decision-makers to optimize customer retention strategies, improve product performance, and drive sustainable revenue growth.

---

## 🎯 Business Problem

E-commerce businesses generate massive amounts of transactional and customer data, but often struggle to answer critical business questions such as:

- Which products generate the highest revenue?
- How effective are customer retention efforts?
- What percentage of customers become repeat buyers?
- Which regions contribute the most sales?
- Which payment gateways drive the highest revenue?
- How does sales performance change over time?
- What is the average value of each customer?
- Which transactions contribute most to profitability?

The objective of this dashboard is to provide a centralized analytics platform that enables data-driven decision-making across sales, customer behavior, product performance, and operational reporting.

---

# 📊 Executive KPIs

## Transaction Performance

| KPI | Value |
|------|--------|
| Net Sales | $4.18M |
| Total Quantity Sold | 7,534 |
| Average Order Value (AOV) | $562.6 |

---

## Customer Purchase Behavior

| KPI | Value |
|------|--------|
| Total Customers | 4,431 |
| Single Order Customers | 2,392 |
| Repeat Customers | 2,039 |

---

## Retention & Customer Value

| KPI | Value |
|------|--------|
| Customer Lifetime Value (LTV) | $943.6 |
| Repeat Purchase Rate | 46.02% |
| Purchase Frequency | 1.68 |

---

# 🔷 1. Sales Performance Analysis

The dashboard provides a complete overview of revenue generation and sales trends.

## Business Questions Answered

- How much revenue has been generated?
- How are sales trending over time?
- Which products contribute the most revenue?
- Which locations generate the highest sales?

---

## Net Sales Trend Analysis

Tracks sales performance across time to identify:

- Revenue growth patterns
- Peak sales periods
- Seasonal fluctuations
- Sales slowdowns

### Key Insight

Sales consistently exceeded **$4M** in revenue, with identifiable peaks and troughs that can support forecasting and promotional planning.

---

## Average Order Value Analysis

Measures customer spending behavior and transaction efficiency.

### Key Insight

An average order value of **$562.6** indicates strong purchasing behavior and healthy transaction sizes.

---

## Quantity Sold Analysis

Tracks total product demand and sales volume performance.

### Key Insight

More than **7,500 units** were sold, providing a solid basis for inventory planning and product optimization.

---

# 🔷 2. Customer Funnel & Retention Analysis

The Customer Funnel section focuses on customer acquisition, loyalty, and purchasing behavior.

---

## Customer Segmentation

Customers are classified into:

- Single Purchase Customers
- Repeat Customers

### Distribution

| Segment | Customers |
|----------|------------|
| Single Order Customers | 2,392 |
| Repeat Customers | 2,039 |

---

## Repeat Purchase Analysis

Measures customer retention effectiveness through:

- Repeat Purchase Rate
- Purchase Frequency
- Customer Loyalty Metrics

### Key Insight

Nearly **46% of customers returned to make additional purchases**, demonstrating strong customer retention performance.

---

## Customer Lifetime Value (CLV)

Evaluates long-term customer contribution to business revenue.

### Key Insight

The average customer generates approximately **$943.6** over their lifecycle.

---

## Business Value

- Improves customer retention strategy
- Supports loyalty program development
- Identifies high-value customer segments
- Drives sustainable revenue growth

---

# 🔷 3. Regional Sales Performance Analysis

The Regional Overview section identifies geographic revenue distribution and market opportunities.

---

## Business Questions Answered

- Which states generate the highest revenue?
- Which cities drive sales performance?
- Where are growth opportunities located?

---

## Province-Level Analysis

Visualizes revenue contribution across states and provinces.

---

## City-Level Revenue Ranking

Ranks cities based on net sales contribution.

### Insights Generated

- Identification of top-performing cities
- Detection of underperforming regions
- Regional growth opportunities

---

## Business Value

- Regional expansion planning
- Targeted marketing campaigns
- Territory optimization
- Market penetration analysis

---

# 🔷 4. Payment Gateway Performance Analysis

This section evaluates customer payment preferences and payment-method revenue contribution.

---

## Payment Methods Analyzed

- Shopify Payments
- PayPal
- Amazon Payments
- Gift Card
- Manual Payments

---

## Revenue Contribution Analysis

Measures:

- Revenue by gateway
- Payment adoption patterns
- Checkout behavior

### Key Insight

**Shopify Payments** contributes the largest share of revenue, indicating strong customer preference for integrated checkout solutions.

---

## Business Value

- Checkout optimization
- Payment strategy improvement
- Customer convenience enhancement
- Revenue risk diversification

---

# 🔷 5. Product Performance Analysis

The Product Analysis section identifies best-selling and highest-revenue-generating product categories.

---

## Business Questions Answered

- Which products generate the highest sales?
- Which categories contribute most revenue?
- Which products require marketing support?

---

## Product Revenue Analysis

Ranks products by net sales contribution.

### Top Performing Categories

- Running Shoes
- Tennis Shoes
- Walking Shoes
- Cycling Shoes

---

## Insights Generated

- Product demand distribution
- Category profitability
- Inventory optimization opportunities

---

## Business Value

- Inventory planning
- Product portfolio optimization
- Pricing strategy enhancement
- Marketing prioritization

---

# 🔷 6. Transaction Details & Drill-Through Analysis

The Details Dashboard provides transaction-level visibility into Shopify sales operations.

Unlike the summary dashboard, this section enables users to investigate individual transactions and validate aggregated KPIs.

---

## Business Questions Answered

- Which customer placed a specific order?
- What products were purchased?
- Which payment gateway was used?
- How much revenue did the transaction generate?
- Which state and city contributed the sale?
- How much tax was collected?

---

## Transaction Attributes Available

| Field |
|---------|
| Order Number |
| Customer ID |
| Customer Name |
| Province |
| City |
| ZIP Code |
| Product Type |
| Payment Gateway |
| Quantity Sold |
| Net Sales |
| Total Tax |
| Total Price |

---

## Transaction Summary Metrics

| Metric | Value |
|---------|--------|
| Total Orders | 7,431 |
| Total Quantity Sold | 7,534 |
| Net Sales | $4.18M |
| Total Tax Collected | $418K |
| Total Revenue | $4.60M |

---

## Interactive Capabilities

Users can:

- Filter transactions by payment gateway
- Analyze state-wise sales
- Investigate customer purchase history
- Validate dashboard KPIs
- Export filtered data
- Drill from summary to transaction level

---

## Business Value

The Details Dashboard serves as the operational reporting layer of the solution and supports:

- Transaction auditing
- Revenue validation
- Customer purchase analysis
- Product-level investigation
- Geographic sales verification

---

# 📈 Key Business Insights

## Sales Insights

- Generated over **$4.18M** in net sales.
- Average order value exceeded **$560**.
- Sales trends reveal recurring peak revenue periods.

---

## Customer Insights

- Nearly half of customers became repeat buyers.
- Customer Lifetime Value exceeds **$940**.
- Retention contributes significantly to long-term revenue.

---

## Product Insights

- Footwear categories dominate sales revenue.
- Product concentration highlights inventory priorities.

---

## Geographic Insights

- Revenue is concentrated among a small group of high-performing cities.
- Regional analysis reveals growth opportunities.

---

## Payment Insights

- Shopify Payments is the dominant payment channel.
- Multiple payment options improve customer flexibility.

---

# 🛠️ Technical Implementation

## Data Modeling

A Star Schema model was implemented for optimized reporting performance.

### Fact Tables

- Fact Orders
- Fact Sales
- Fact Transactions
- Fact Customer Purchases

### Dimension Tables

- Dim Customer
- Dim Product
- Dim Geography
- Dim Date
- Dim Payment Gateway

---

## Power Query Transformations

The ETL process included:

- Data Cleaning
- Null Value Handling
- Data Type Standardization
- Relationship Creation
- Derived Columns
- Data Validation

---

## DAX Measures

```DAX
Net Sales

Total Quantity Sold

Average Order Value

Total Customers

Repeat Customers

Repeat Rate %

Purchase Frequency

Customer Lifetime Value

Revenue by Gateway

Revenue by Product Type

Sales Growth %

Total Tax

Total Revenue
```

---

# 🎨 Dashboard Features

## Interactive Navigation

- Shopify Analysis Dashboard
- Transaction Details Dashboard

---

## Dynamic Filters

Users can filter by:

- Sales Measure
- Payment Gateway
- Province
- City
- Product Category

---

## User Experience Enhancements

- Dynamic Slicers
- Cross Filtering
- Drill Through
- KPI Cards
- Geographic Mapping
- Interactive Tooltips

---

# 🧰 Tools & Technologies

| Tool | Purpose |
|--------|----------|
| Power BI Desktop | Dashboard Development |
| Power Query | Data Transformation |
| DAX | KPI & Measure Development |
| Excel / CSV | Source Data |
| Data Modeling | Star Schema Design |

---

# 📷 Dashboard Screenshots

## Shopify Sales & Customer Funnel Dashboard

<img width="1131" height="652" alt="image" src="https://github.com/user-attachments/assets/18b2c79a-eff5-4d01-bca3-839460d494f3" />

---

## Transaction Details Dashboard

<img width="1266" height="737" alt="image" src="https://github.com/user-attachments/assets/fd4b2a83-e051-4872-b5d8-e731a283f3c4" />

---

# 📂 Project Structure

```text
Shopify-Sales-Customer-Funnel-Analytics/
│
├── Dataset/
│   ├── Orders.xlsx
│   ├── Customers.xlsx
│   ├── Products.xlsx
│   └── Transactions.xlsx
│
├── Dashboard/
│   └── Shopify_Sales_Customer_Funnel.pbix
│
├── Images/
│   ├── shopify-dashboard.png
│   └── shopify-details.png
│
└── README.md
```

---

# 📌 Conclusion

The **Shopify Sales & Customer Funnel Analytics Dashboard** provides a complete e-commerce analytics solution by combining sales performance, customer retention, product analytics, geographic insights, payment gateway performance, and transaction-level reporting into a single interactive Power BI experience.

The dashboard enables business stakeholders to monitor performance, identify growth opportunities, improve customer retention, optimize product strategy, and make informed decisions through data-driven insights.

---

### ⭐ Project Summary

> An interactive Power BI dashboard that analyzes Shopify sales performance, customer behavior, retention metrics, product profitability, payment gateway contribution, and transaction-level activity to support data-driven e-commerce growth strategies.
