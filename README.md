# Olist E-Commerce Customer Analytics Dashboard

### 📊 An interactive Power BI dashboard exploring 99K+ Brazilian e-commerce orders

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Power BI](https://img.shields.io/badge/Power%20BI-Report-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Formula%20Language-blue)

> **Build status:** No automated build or CI workflow is configured for this Power BI report.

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

## ✨ Key Features

- Six report pages for executive overview, sales, customers, delivery, payments, and recommendations.
- Synchronized Year, Month, and State slicers with visual cross-filtering and highlighting.
- DAX measures for sales, orders, customer retention, delivery performance, reviews, and payment mix.
- RFM customer segmentation for recency, frequency, and monetary analysis.
- Power Query preparation and a dimensional data model for marketplace orders and related entities.
- In-report insights that summarize observed business patterns and recommendations.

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
- **Peak sales period:** Sales peaked in November 2017 at R$ 0.99M.

> Dashboard values are a snapshot of the historical report and may differ slightly after slicer selection or source refresh.

---

## 💡 Business Recommendations

- Prioritize carrier and fulfillment improvements in high-risk states such as AL, MA, and SE.
- Improve estimated delivery dates and proactively communicate delays to reduce customer dissatisfaction.
- Introduce targeted retention campaigns, loyalty benefits, or post-purchase cross-sell offers.
- Protect inventory for leading categories and prepare operational capacity around sales peaks.
- Plan additional inventory, staffing, and marketing capacity for the November sales peak.
- Continue supporting installment programs where they influence basket size, while monitoring repayment risk.

---

## 🗂️ Dataset

**Source:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

The dataset contains information from approximately 99K marketplace orders, including orders, items, payments, reviews, customers, sellers, products, geographic data, and category translations.
The source dataset is not included in this repository; its terms are governed by its provider and are separate from this project's MIT license.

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

## 📐 DAX Measures

The report stores reusable measures in the `_Measures` table. The formulas below cover the main sales, delivery, customer, and payment KPIs.

### Total Sales

```dax
Total Sales =
CALCULATE(
    SUM(olist_order_items_dataset[price]),
    olist_orders_dataset[order_status] <> "canceled"
)
```

### Average Order Value

```dax
Avg Order Value = DIVIDE([Total Sales], [Total Orders])
```

### Late Delivery Percentage

```dax
Late Delivery % =
DIVIDE(
    [Late Orders],
    [Delivered Orders]
)
```

### Repeat Customer Percentage

```dax
Repeat Customer % =
VAR CustomerOrders =
    ADDCOLUMNS(
        VALUES(olist_orders_dataset[customer_unique_id]),
        "@Orders", CALCULATE(DISTINCTCOUNT(olist_orders_dataset[order_id]))
    )
VAR RepeatCustomers =
    COUNTROWS(FILTER(CustomerOrders, [@Orders] > 1))
RETURN
    DIVIDE(RepeatCustomers, [Customers Ordered])
```

### Payment Mix Percentage

```dax
Payment Mix % =
DIVIDE(
    [Payment Value],
    CALCULATE(
        [Payment Value],
        ALL(olist_order_payments_dataset[payment_type])
    )
)
```

For the complete formula reference, including DAX calculated columns, calculated tables, RFM segmentation, delivery, review, customer, payment, and insight measures, see [DAX_Formulas.md](DAX_Formulas.md).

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

## 🧰 Prerequisites and Dependencies

- Windows
- [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/) to open and interact with the `.pbix` report.
- Git, if you want to clone the repository.

The report's calculations and data model are contained in the Power BI file. There are no Python, Node.js, or other package dependencies, so `requirements.txt` and `package.json` do not apply. The linked Olist public dataset is only needed if you want to recreate or refresh the report from source data.

## 📥 Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/rosan2004/Olist-E-commerce-Customer-Analytics-Dashboard-Power-BI-.git
   ```

2. Change to the project directory:

   ```bash
   cd Olist-E-commerce-Customer-Analytics-Dashboard-Power-BI-
   ```

3. Install and launch [Power BI Desktop](https://powerbi.microsoft.com/desktop/) on Windows.
4. Open `Olist_Ecommerce_Customer_Analytics.pbix` in Power BI Desktop.

Alternatively, download the `.pbix` file directly from the repository and open it in Power BI Desktop.

## ▶️ Usage

The report is an interactive desktop dashboard, not a command-line application. Open the PBIX file, then:

1. Choose Year, Month, or State in the synchronized slicers.
2. Select chart elements to cross-filter or highlight related visuals.
3. Visit the six report pages using the page navigation: Overview, Sales, Customers, Delivery, Payments, and Insights.

PowerShell can open the report from the project directory:

```powershell
Start-Process .\Olist_Ecommerce_Customer_Analytics.pbix
```

The report's DAX calculated columns, tables, and measures are documented in [DAX_Formulas.md](DAX_Formulas.md).

## ⚙️ Configuration

No environment variables or application configuration files are used. The report's data model and calculations are stored in the Power BI file. If you refresh or rebuild it from source, use the [Olist dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) and update data-source paths in Power BI as needed.

## 🔌 API

Not applicable: this repository contains a Power BI report and formula reference; it does not expose an application API.

## 🧪 Testing

There is no automated test suite or CI pipeline. To manually verify the report:

1. Open the PBIX file in Power BI Desktop and confirm all six report pages load.
2. Change the Year, Month, and State slicers and verify that the visuals respond.
3. Select chart elements and confirm cross-filtering/highlighting works.
4. Compare displayed measures with the definitions in [DAX_Formulas.md](DAX_Formulas.md).

If Power BI reports a missing source, check the dataset connection in Power BI Desktop. The repository does not include the raw Kaggle CSV files.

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
├── .gitignore                                  # Power BI temporary files and OS metadata
├── CONTRIBUTING.md                             # Fork, branch, commit, and PR workflow
├── DAX_Formulas.md                             # DAX calculations and model notes
├── LICENSE                                     # MIT license
├── README.md                                   # Project guide and dashboard overview
├── Olist_Ecommerce_Customer_Analytics.pbix     # Interactive Power BI report
├── Customers.png                               # Customer analytics page screenshot
├── Delivery.png                                # Delivery performance page screenshot
├── Insights and Recommendations.png            # Insights page screenshot
├── Models.png                                  # Data model screenshot
├── Overview.png                                # Executive overview screenshot
├── Payment.png                                 # Payments page screenshot
├── Sales.png                                   # Sales and products page screenshot
└── Formula                                     # Empty placeholder file
```

The repository is kept flat because it contains a single report and its supporting assets. `Formula` is not required to open or use the dashboard.

## 🤝 Contributing

Contributions such as clearer formula explanations, report usability improvements, and corrected documentation are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) for the fork, branch, commit, and pull request workflow.

This repository contains no conventional application source file with functions or classes to annotate. The report calculations are DAX expressions, and their purposes and usage are documented in `DAX_Formulas.md`.

## 📜 License

This project is released under the [MIT License](LICENSE).

---

## 👤 Author

**Rosan Choudhury**

- GitHub: [@rosan2004](https://github.com/rosan2004)
- Questions or suggestions: [Open a repository issue](https://github.com/rosan2004/Olist-E-commerce-Customer-Analytics-Dashboard-Power-BI-/issues)

---

## 🙏 Acknowledgements

- Olist and Kaggle for the public Brazilian e-commerce dataset.
- The open-source analytics community for documenting marketplace and e-commerce analysis patterns.
