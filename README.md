# Olist E-Commerce Customer Analytics Dashboard

### A six-page Power BI dashboard analyzing 99K+ Brazilian e-commerce orders

![Overview Dashboard](Overview.png)

## 📌 Project Overview

This project delivers an interactive business intelligence solution for the Olist marketplace. It transforms approximately 99K order records into actionable insights across sales performance, customer behavior, delivery operations, payment trends, and regional performance.

The report combines an analytical data model with synchronized slicers and executive KPIs, enabling users to explore both high-level trends and detailed product, customer, and logistics patterns.

**Primary questions answered**

- Where is revenue concentrated across categories, products, states, and time?
- Which customer segments drive repeat purchasing and retention?
- How does delivery performance vary by state and month?
- How does delivery delay affect customer review scores?
- Which payment methods and installment patterns dominate purchasing behavior?

---

## 📊 Dashboard at a Glance

| Metric | Dashboard Value |
|---|---:|
| Total sales | R$ 13.59M |
| Total orders | 96K |
| Unique customers | 93.356K |
| Average order value | R$ 140.88 |
| Average review | 4.10 |
| Late delivery rate | 6.77% |
| Repeat customer rate | 3.00% |
| Payment value | R$ 16.01M |
| Credit card share | 78.34% |

---

## 🖥️ Dashboard Pages

### 1. Executive Overview

Provides a consolidated view of sales, orders, customer value, review scores, delivery performance, monthly trends, category leaders, and state-level order distribution.

![Executive Overview](Overview.png)

### 2. Sales and Products

Analyzes seller performance, category share, weekday sales, and the products contributing the most units and revenue.

![Sales and Products](Sales.png)

### 3. Customer Analytics

Uses customer-level identifiers to examine city concentration, RFM segments, customer value, and the new-versus-repeat customer mix.

![Customer Analytics](Customers.png)

### 4. Delivery Performance

Tracks delivery duration, late-delivery rates, delivery hotspots, monthly trends, and the relationship between delivery status and review scores.

![Delivery Performance](Delivery.png)

### 5. Payments

Reviews payment value and order volume, payment-type mix, installment distributions, average payment per method, and payment trends over time.

![Payments](Payment.png)

### 6. Insights and Recommendations

Converts dashboard patterns into concise business insights and recommended actions.

![Insights and Recommendations](Insights%20and%20Recommendations.png)

---

## 🔑 Key Findings

- **Delivery satisfaction:** Late orders average 2.3 review points versus 4.2 for on-time orders.
- **Regional delivery risk:** Alagoas (AL) has the highest late-delivery rate at 21.4%, compared with 6.77% overall.
- **Retention opportunity:** Only 3% of customers placed more than one order.
- **Sales concentration:** `health_beauty` is the leading category, contributing 9.3% of total sales.
- **Payment preference:** Credit cards account for 78.34% of payment value.
- **Payment behavior:** The average credit-card transaction uses approximately 2.85 installments.

> Dashboard values are a snapshot of the historical report and may differ slightly after slicer selection or source refresh.

---

## 💡 Business Recommendations

- Prioritize carrier and fulfillment improvements in high-risk states such as AL, MA, and SE.
- Improve estimated delivery dates and proactively communicate delays to reduce customer dissatisfaction.
- Introduce targeted retention campaigns, loyalty benefits, or post-purchase cross-sell offers.
- Protect inventory for leading categories and prepare operational capacity around sales peaks.
- Continue supporting installment programs where they influence basket size, while monitoring repayment risk.

---

## 🗂️ Dataset

**Source:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

The dataset contains information from approximately 99K marketplace orders, including orders, items, payments, reviews, customers, sellers, products, geographic data, and category translations.

| Attribute | Description |
|---|---|
| Analysis period | 2016–2018, with trend charts focused on January 2017–August 2018 |
| Fact data | Orders and order items |
| Customer identity | `customer_unique_id` |
| Delivery metrics | Delivered date, estimated date, and review score |
| Sales basis | Item price excluding freight |
| Payment basis | Transaction value including freight |

---

## 🧹 Data Preparation

Power Query was used to clean and standardize the source tables:

| Data issue | Applied treatment |
|---|---|
| Portuguese category names | Joined with the category-translation table |
| Missing category names | Replaced with `Unknown` |
| Delivery timestamps | Converted to date values for accurate same-day comparisons |
| Order-level customer identifiers | Used `customer_unique_id` for customer and retention analysis |
| Duplicate geolocation records | Aggregated to one coordinate per zip-prefix value |
| Canceled orders | Excluded consistently from sales measures |

---

## 🧱 Data Model

The report uses a dimensional model with separate fact and dimension tables. Relationships are predominantly one-to-many and use single-direction filtering.

![Data Model](Models.png)

The model separates order-level transactions, item-level sales, customer attributes, seller and product dimensions, geography, payment information, reviews, and the date table.

---

## 📐 Analytical Logic

Selected DAX patterns used in the report include:

| Measure or logic | Purpose |
|---|---|
| `Total Sales` | Calculates item revenue while excluding canceled orders |
| `Total Orders` | Counts distinct non-canceled orders |
| `Avg Order Value` | Divides total sales by order count |
| `Late Delivery %` | Calculates late delivered orders as a share of delivered orders |
| `Repeat Customer %` | Identifies customers with more than one `customer_unique_id` |
| `Avg Review (Item Context)` | Preserves review context across product and seller filters |
| `Payment Mix %` | Calculates a payment type's share using context controls |
| RFM segmentation | Groups customers by recency, frequency, and monetary value |

---

## 🛠️ Tools and Skills

- Microsoft Power BI
- Power Query (M)
- DAX
- Relational data modeling
- Star-schema design
- Customer segmentation
- Time-series analysis
- Delivery and operational KPI analysis
- Executive dashboard design
- Data storytelling and recommendations

---

## ▶️ How to Use

### Requirements

- [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/)
- Windows operating system

### Opening the Report

1. Download `Olist_Ecommerce_Customer_Analytics.pbix`.
2. Open the file in Power BI Desktop.
3. Use the synchronized Year, Month, and State slicers to filter the dashboard.
4. Use visual-level filters and cross-highlighting to drill into categories, states, and customers.

---

## ⚠️ Limitations

- The RFM table is calculated across the full order population, so some RFM results are not affected by every report slicer.
- Most customers place only one order, making repeat-purchase frequencies small and sensitive to filtering.
- State-level late-delivery rates should be interpreted with order volume; low-volume states can be volatile.
- The dataset represents a historical period and should not be treated as current market performance.
- Sales use item price, while payment values include freight, so they are not directly interchangeable.

---

## 📁 Repository Structure

```text
.
├── Olist_Ecommerce_Customer_Analytics.pbix
├── Overview.png
├── Sales.png
├── Customers.png
├── Delivery.png
├── Payment.png
├── Insights and Recommendations.png
├── Models.png
└── README.md
```

---

## 👤 Author

**Rosan Choudhury**

---

## 🙏 Acknowledgements

- Olist and Kaggle for the public Brazilian e-commerce dataset.
- The open-source analytics community for documenting marketplace and e-commerce analysis patterns.
