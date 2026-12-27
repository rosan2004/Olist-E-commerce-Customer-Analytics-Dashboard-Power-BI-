# Formula Reference: Olist E-commerce Power BI Project

All calculated columns, tables, measures and Power Query steps used in the report, grouped by purpose.

**Notes**
- Table names follow the model: `olist_orders_dataset`, `olist_order_items_dataset`, `olist_order_payments_dataset`, `olist_order_reviews_dataset`, `olist_customers_dataset`, `olist_sellers_dataset`, `olist_products_dataset`, `product_category_name_translation`.
- Calculated columns and tables are created with **New column** and **New table**. Measures are created with **New measure** and stored in the `_Measures` table.
- Adjust table or column names if yours differ.

---

## 1. Calculated columns

### On `olist_orders_dataset`

**customer_unique_id** (identifies the real customer, because `customer_id` changes per order)
```dax
customer_unique_id = RELATED(olist_customers_dataset[customer_unique_id])
```

**Is Late** (1 = late, 0 = on time, blank = not delivered)
```dax
Is Late = 
IF(
    ISBLANK(olist_orders_dataset[order_delivered_customer_date]), BLANK(),
    IF(olist_orders_dataset[order_delivered_customer_date] > olist_orders_dataset[order_estimated_delivery_date], 1, 0)
)
```

**Delivery Status**
```dax
Delivery Status = 
IF(ISBLANK(olist_orders_dataset[Is Late]), "Not delivered",
IF(olist_orders_dataset[Is Late] = 1, "Late", "On time"))
```

**Year**
```dax
Year = YEAR(olist_orders_dataset[order_purchase_timestamp])
```

**Month Name** (sort by the `Month` column)
```dax
Month Name = 
SWITCH(
    olist_orders_dataset[Month],
    1, "Jan", 2, "Feb", 3, "Mar", 4, "Apr", 5, "May", 6, "Jun",
    7, "Jul", 8, "Aug", 9, "Sep", 10, "Oct", 11, "Nov", 12, "Dec"
)
```

**Day Name** (sort by `Day of Week`)
```dax
Day Name = 
SWITCH(
    olist_orders_dataset[Day of Week],
    0, "Sun", 1, "Mon", 2, "Tue", 3, "Wed", 4, "Thu", 5, "Fri", 6, "Sat"
)
```

**Year-Month** (single continuous time axis)
```dax
Year-Month = FORMAT(olist_orders_dataset[order_purchase_timestamp], "yyyy-MM")
```

### On `RFM`

**R Score** (lower recency is better, so it is scored in reverse)
```dax
R Score = 
IF(RFM[Recency] <= PERCENTILE.INC(RFM[Recency], 0.33), 3,
IF(RFM[Recency] <= PERCENTILE.INC(RFM[Recency], 0.66), 2, 1))
```

**F Score** (fixed rules, because about 97% of customers order only once)
```dax
F Score = IF(RFM[Frequency] >= 3, 3, IF(RFM[Frequency] = 2, 2, 1))
```

**M Score**
```dax
M Score = 
IF(RFM[Monetary] >= PERCENTILE.INC(RFM[Monetary], 0.66), 3,
IF(RFM[Monetary] >= PERCENTILE.INC(RFM[Monetary], 0.33), 2, 1))
```

**Segment**
```dax
Segment = 
SWITCH(TRUE(),
    RFM[F Score] >= 2 && RFM[R Score] >= 2, "Loyal",
    RFM[F Score] >= 2, "At Risk",
    RFM[R Score] = 3 && RFM[M Score] = 3, "Big Recent Spenders",
    RFM[R Score] = 3, "New / Recent",
    RFM[R Score] = 1 && RFM[M Score] = 3, "Lost High Value",
    RFM[R Score] = 1, "Lost",
    "Needs Attention")
```

---

## 2. Calculated tables

**RFM** (one row per customer, blank IDs removed so the table can sit on the "one" side of a relationship)
```dax
RFM = 
VAR Snapshot = MAX(olist_orders_dataset[order_purchase_timestamp]) + 1
RETURN
ADDCOLUMNS(
    FILTER(
        VALUES(olist_orders_dataset[customer_unique_id]),
        NOT ISBLANK(olist_orders_dataset[customer_unique_id]) && olist_orders_dataset[customer_unique_id] <> ""
    ),
    "Recency", DATEDIFF(CALCULATE(MAX(olist_orders_dataset[order_purchase_timestamp])), Snapshot, DAY),
    "Frequency", CALCULATE(DISTINCTCOUNT(olist_orders_dataset[order_id])),
    "Monetary", CALCULATE(SUM(olist_order_items_dataset[price]))
)
```

**RFM relationship** (set up in Model view)

| From | To | Cardinality | Filter direction |
|---|---|---|---|
| `RFM[customer_unique_id]` | `olist_customers_dataset[customer_unique_id]` | One to many | Single (RFM filters customers) |

Without the blank filter, Power BI rejects the relationship with the error "contains blank values and this is not allowed for columns on the one side". Do not also relate `RFM` to the orders table, because two paths would make Power BI deactivate one.

**Dim_Date** (optional date table, marked as the date table)
```dax
Dim_Date =
ADDCOLUMNS(
    CALENDAR(DATE(2016,9,1), DATE(2018,10,31)),
    "Year", YEAR([Date]),
    "Month Number", MONTH([Date]),
    "Month", FORMAT([Date], "MMM"),
    "Year-Month", FORMAT([Date], "yyyy-MM")
)
```

**Customer Type** (helper for the new vs repeat donut): created with **Enter data**, one column `Type` with the rows `One-time` and `Repeat`. It has no relationships.

---

## 3. Measures

### Sales
```dax
Total Sales = 
CALCULATE(
    SUM(olist_order_items_dataset[price]),
    olist_orders_dataset[order_status] <> "canceled"
)

Total Orders = 
CALCULATE(
    DISTINCTCOUNT(olist_orders_dataset[order_id]),
    olist_orders_dataset[order_status] <> "canceled"
)

Avg Order Value = DIVIDE([Total Sales], [Total Orders])

Items Sold = 
CALCULATE(COUNTROWS(olist_order_items_dataset), olist_orders_dataset[order_status] <> "canceled")

Avg Price = DIVIDE([Total Sales], [Items Sold])

Avg Freight = 
DIVIDE(
    CALCULATE(SUM(olist_order_items_dataset[freight_value]), olist_orders_dataset[order_status] <> "canceled"),
    [Items Sold]
)
```

### Delivery
```dax
Delivered Orders = 
CALCULATE(COUNTROWS(olist_orders_dataset), NOT ISBLANK(olist_orders_dataset[Is Late]))

Late Orders = 
CALCULATE(COUNTROWS(olist_orders_dataset), olist_orders_dataset[Is Late] = 1)

Late Delivery % = DIVIDE([Late Orders], [Delivered Orders])

Avg Delivery Days = 
AVERAGEX(
    FILTER(olist_orders_dataset, NOT ISBLANK(olist_orders_dataset[order_delivered_customer_date])),
    DATEDIFF(olist_orders_dataset[order_purchase_timestamp], olist_orders_dataset[order_delivered_customer_date], DAY)
)

Avg Delay Days (Late Only) = 
AVERAGEX(
    FILTER(olist_orders_dataset, olist_orders_dataset[Is Late] = 1),
    DATEDIFF(olist_orders_dataset[order_estimated_delivery_date], olist_orders_dataset[order_delivered_customer_date], DAY)
)
```

### Reviews
```dax
Avg Review Score = AVERAGE(olist_order_reviews_dataset[review_score])

Avg Review Late = 
CALCULATE(AVERAGE(olist_order_reviews_dataset[review_score]), olist_orders_dataset[Is Late] = 1)

Avg Review On Time = 
CALCULATE(AVERAGE(olist_order_reviews_dataset[review_score]), olist_orders_dataset[Is Late] = 0)

-- Respects product and seller filters, which reach items but not reviews
Avg Review (Item Context) = 
CALCULATE(
    AVERAGE(olist_order_reviews_dataset[review_score]),
    TREATAS(VALUES(olist_order_items_dataset[order_id]), olist_order_reviews_dataset[order_id])
)
```

### Customers
```dax
Customers Ordered = DISTINCTCOUNT(olist_orders_dataset[customer_unique_id])

Repeat Customers = 
VAR CustomerOrders =
    ADDCOLUMNS(
        VALUES(olist_orders_dataset[customer_unique_id]),
        "@Orders", CALCULATE(DISTINCTCOUNT(olist_orders_dataset[order_id]))
    )
RETURN
    COUNTROWS(FILTER(CustomerOrders, [@Orders] > 1))

Repeat Customer % = DIVIDE([Repeat Customers], [Customers Ordered])

New Customers = [Customers Ordered] - [Repeat Customers]

Avg Orders per Customer = 
DIVIDE(DISTINCTCOUNT(olist_orders_dataset[order_id]), [Customers Ordered])

Avg Spend per Customer = DIVIDE([Total Sales], [Customers Ordered])

Customers by Type = 
SWITCH(
    SELECTEDVALUE('Customer Type'[Type]),
    "One-time", [New Customers],
    "Repeat", [Repeat Customers]
)

Segment Customers = DISTINCTCOUNT(RFM[customer_unique_id])

-- Data quality check: orders that did not match a customer
Orders Without Customer = 
COUNTROWS(FILTER(olist_orders_dataset, ISBLANK(olist_orders_dataset[customer_unique_id])))
```

With the RFM relationship in place, `Total Sales`, `Total Orders` and the other measures can be sliced by `RFM[Segment]`, for example Total Sales by segment.

### Payments
```dax
Payment Value = 
CALCULATE(
    SUM(olist_order_payments_dataset[payment_value]),
    olist_orders_dataset[order_status] <> "canceled"
)

Payment Orders = 
CALCULATE(
    DISTINCTCOUNT(olist_order_payments_dataset[order_id]),
    olist_orders_dataset[order_status] <> "canceled"
)

Avg Payment per Order = DIVIDE([Payment Value], [Payment Orders])

Avg Installments = AVERAGE(olist_order_payments_dataset[payment_installments])

Payment Mix % = 
DIVIDE(
    [Payment Value],
    CALCULATE([Payment Value], ALL(olist_order_payments_dataset[payment_type]))
)

Credit Card Share = 
CALCULATE([Payment Mix %], olist_order_payments_dataset[payment_type] = "credit_card")

Boleto Share = 
CALCULATE([Payment Mix %], olist_order_payments_dataset[payment_type] = "boleto")
```

### Insight text (Insights page)
```dax
Insight Late Reviews = 
"Late orders average " & FORMAT([Avg Review Late], "0.0") & " stars vs " & FORMAT([Avg Review On Time], "0.0") & " for on-time orders."

Insight Late State = 
VAR T = TOPN(1, FILTER(VALUES(olist_customers_dataset[state]), [Delivered Orders] >= 100), [Late Delivery %], DESC)
RETURN
"Highest late rate: " & MAXX(T, olist_customers_dataset[state]) & " at " & FORMAT(MAXX(T, [Late Delivery %]), "0.0%") & " vs " & FORMAT([Late Delivery %], "0.0%") & " overall."

Insight Top Category = 
VAR T = TOPN(1, VALUES(product_category_name_translation[product_category_name_english]), [Total Sales], DESC)
RETURN
MAXX(T, product_category_name_translation[product_category_name_english]) & " leads sales with " & FORMAT(DIVIDE(MAXX(T, [Total Sales]), [Total Sales]), "0.0%") & " of revenue."

Insight Repeat = 
"Only " & FORMAT([Repeat Customer %], "0.0%") & " of customers ordered more than once."

Insight Payments = 
"Credit cards make up " & FORMAT([Credit Card Share], "0%") & " of payment value, with an average of " & FORMAT([Avg Installments], "0.0") & " installments."

Insight Peak Month = 
VAR T = TOPN(1, VALUES(olist_orders_dataset[Year-Month]), [Total Sales], DESC)
RETURN
"Sales peaked in " & MAXX(T, olist_orders_dataset[Year-Month]) & " at R$ " & FORMAT(MAXX(T, [Total Sales]) / 1000000, "0.00") & "M."
```

---

## 4. Power Query (M) steps

**Standardize category names**
```
= Table.TransformColumns(Prev, {{"product_category_name", each if _ = null or Text.Trim(_) = "" then "unknown" else Text.Lower(Text.Trim(_)), type text}})
```

**Pad zip codes to 5 digits** (customers, sellers and geolocation)
```
= Table.TransformColumns(Prev, {{"zip_code", each Text.PadStart(Text.From(_), 5, "0"), type text}})
```

**Collapse geolocation to one row per zip code**
```
let
    Source  = olist_geolocation_dataset,
    Padded  = Table.TransformColumns(Source, {{"zip_code", each Text.PadStart(Text.From(_), 5, "0"), type text}}),
    Grouped = Table.Group(Padded, {"zip_code"}, {
        {"Latitude",  each List.Average([geolocation_lat]), type number},
        {"Longitude", each List.Average([geolocation_lng]), type number}})
in
    Grouped
```

**Convert delivery dates to Date type** so same-day deliveries are not counted as late
```
= Table.TransformColumnTypes(Prev, {{"order_delivered_customer_date", type date}, {"order_estimated_delivery_date", type date}})
```

**Keep the latest review per order**
```
= Table.Distinct(Table.Buffer(Table.Sort(Prev, {{"review_creation_date", Order.Descending}})), {"order_id"})
```

---

## 5. Where each formula is used

| Page | Formulas used |
|---|---|
| Overview | Total Sales, Total Orders, Avg Order Value, Late Delivery %, Avg Review (Item Context), Repeat Customer % |
| Sales | Total Sales, Items Sold, Avg Price, Avg Freight, Avg Review (Item Context), Day Name |
| Customers | Customers Ordered, Repeat Customer %, New Customers, Avg Orders per Customer, Avg Spend per Customer, RFM table and Segment, Segment Customers |
| Delivery | Late Delivery %, Avg Delivery Days, Avg Delay Days (Late Only), Avg Review Score, Delivery Status |
| Payments | Payment Value, Payment Orders, Avg Payment per Order, Avg Installments, Payment Mix %, Credit Card Share |
| Insights | The six `Insight ...` text measures |

## 6. Key modeling decisions

- Canceled orders are excluded inside each sales and payment measure, so every page uses the same definition.
- `customer_unique_id` is used for all customer measures, because `customer_id` is created per order.
- `Avg Review (Item Context)` uses `TREATAS` so category and seller visuals filter the review score correctly.
- The RFM table is related to `olist_customers_dataset` on `customer_unique_id` (one to many, single direction), so segments can filter sales and order visuals.
- RFM values are calculated once across all orders, so the date and state slicers do not recalculate the segments.
- Zip codes are padded to 5 digits in customers, sellers and the geography table, so leading zeros are not lost and the keys match.
