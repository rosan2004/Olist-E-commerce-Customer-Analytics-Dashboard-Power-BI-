# Olist E-commerce Customer Analytics Dashboard (Power BI)

An interactive 6-page Power BI report analyzing sales, customers, delivery performance and payments for a Brazilian online marketplace.

![Overview page](images/overview.png)
<!-- Add a screenshot of each page in an /images folder -->

## Business question

> Where is revenue concentrated, how well are orders delivered, and how do delivery performance and customer behavior affect satisfaction and repeat purchases?

## Dataset

- **Source:** Brazilian E-Commerce Public Dataset by Olist (Kaggle).
- **Tables used (9):** orders, order items, payments, reviews, customers, sellers, products, geolocation, product category translation.
- **Period analyzed:** January 2017 to August 2018. Late 2016 and the end of 2018 contain only a few orders, so they are excluded from trend charts.
- **Scale:** about 99K orders and 96K unique customers.

## Data preparation (Power Query)

| Issue | Treatment |
|---|---|
| Portuguese category names | Merged with the translation table to use English names |
| Missing category names | Replaced with "Unknown" so revenue is not lost |
| Date/time columns | Delivered and estimated delivery dates converted to **Date** type so same-day deliveries are not counted as late |
| `customer_id` is created per order | Used `customer_unique_id` for all customer-level analysis |
| Geolocation has many rows per zip prefix | Reduced to one row per zip code (average coordinates) before relating it to customers and sellers |
| Orders with more than one review | `[confirm: kept the latest review per order]` |
| Canceled orders | Excluded from sales measures inside the DAX, so the exclusion is consistent on every page |

## Data model

Star-schema style model with order and order-item tables as facts, and customers, products, sellers, geography and a date table as dimensions. All relationships are one-to-many with single-direction filtering.

![Data model](images/model.png)

## Dashboard pages

1. **Overview:** KPI cards (Total Sales, Total Orders, Average Order Value, Late Delivery %, Average Review Score, Repeat Customer %), monthly sales trend, top categories and orders by state.
2. **Sales and Products:** top sellers, category treemap, sales by day of week, top categories table.
3. **Customers:** customers by city, RFM segments, new vs repeat customers.
4. **Delivery:** late delivery % by state and month, average delivery days and delay, and review score for late vs on-time orders.
5. **Payments:** payment type mix, installments, average payment per order, payment mix over time.
6. **Insights:** live, data-driven findings with recommendations.

Slicers for year, month and state are synced across pages.

## Key DAX measures

| Measure | Purpose |
|---|---|
| `Total Sales` | Item revenue excluding canceled orders |
| `Total Orders` | Distinct non-canceled orders |
| `Avg Order Value` | Total Sales divided by Total Orders |
| `Late Delivery %` | Late orders divided by delivered orders (uses an `Is Late` column) |
| `Repeat Customer %` | Customers with more than one order, by `customer_unique_id` |
| `Avg Review (Item Context)` | Review score that respects product and seller filters (`TREATAS`) |
| `Payment Mix %` | Share of payment value per payment type (`ALL`) |
| `Segment` (RFM table) | Recency, frequency and monetary segmentation |

## Key findings

> Fill these in from your Insights page. Keep each finding to one sentence with a number.

1. **Delivery and satisfaction:** Late orders average **[X]** stars vs **[Y]** for on-time orders.
2. **Delivery hotspots:** **[state]** has the highest late rate at **[X]%**, against **[Y]%** overall.
3. **Sales concentration:** **[category]** leads revenue with **[X]%** of sales.
4. **Retention:** Only **[X]%** of customers ordered more than once.
5. **Payments:** Credit cards make up **[X]%** of payment value, averaging **[Y]** installments.
6. **Seasonality:** Sales peaked in **[month]** at R$ **[X]M**.

## Recommendations

- Improve delivery reliability in the highest-late regions, and set more realistic delivery estimates.
- Add post-purchase offers or a loyalty program to raise repeat purchases.
- Support high-value baskets with installment promotions.
- Plan stock and delivery capacity ahead of the seasonal peak.

## Limitations

- The RFM table is calculated across all orders, so date and state slicers do not filter it.
- About 97% of customers have a single order, so frequency scoring uses fixed rules instead of percentiles.
- Late-delivery rates for states with few orders are volatile, so interpret them with the order count.
- The data is a historical sample, so the findings describe that period, not current performance.
- Sales use item price (excluding freight). Payment totals include freight, so the two figures differ by design.

## Skills demonstrated

Power Query data cleaning, data modeling (star schema, relationships), DAX (CALCULATE, TREATAS, iterators, time and RFM logic), KPI design, conditional formatting, slicer synchronization, and data storytelling.

## How to open

1. Download the `.pbix` file from this repository.
2. Open it in Power BI Desktop (free).
3. Use the slicers on the left of each page to explore.

## Files

- `Olist_Dashboard.pbix`: the Power BI report
- `images/`: page and model screenshots
- `README.md`: this file

## Author

**Rosan Choudhury**
