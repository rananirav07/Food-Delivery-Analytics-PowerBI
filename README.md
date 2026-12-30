# Food Delivery Analysis in Power BI

I built this report to understand how order volume, delivery delays and cancellations affect food delivery sales in Bengaluru. It covers 200,000 orders placed between 1 January 2023 and 26 September 2025.

One question I wanted to answer was why revenue grew in August 2025. Were customers spending more per order, or were more orders getting completed? The report helped me separate those two effects.

[Power BI Dashboard](./Food-Delivery-Analytics-Teal.pbix) | [PDF Report](./Food-Delivery-Analytics.pdf) | [Dataset](./Dataset/dataset.xlsx)

## Dashboard Preview

### 1. Executive Overview

![Executive Overview](Screenshots/Executive_Overview.png)

### 2. Customer Analysis

![Customer Analysis](Screenshots/Customer_Analysis.png)

### 3. Restaurant Analysis

![Restaurant Analysis](Screenshots/Restaurant_Analysis.png)

### 4. Delivery and Operations

![Delivery and Operations](Screenshots/Delivery_Operations.png)

### 5. Revenue and Sales Analysis

![Revenue and Sales Analysis](Screenshots/Revenue_Sales_Analysis.png)

### 6. Geographical Analysis

![Geographical Analysis](Screenshots/Geographical_Analysis.png)

## What I found

### August revenue grew because more orders were completed

| Metric | July 2025 | August 2025 |
| --- | ---: | ---: |
| Completed orders | 5,523 | 5,614 |
| Average order value | ₹828.88 | ₹825.26 |
| Revenue | ₹45,77,901 | ₹46,33,011 |

Revenue increased by **1.20%**. The additional 91 completed orders more than offset the ₹3.62 drop in average order value. I used July and August for this comparison because September ends on the 26th in this dataset.

### Almost one in ten orders was cancelled

Of the 200,000 orders, 160,227 were marked Delivered, 19,826 were Delayed and 19,947 were Cancelled. The cancelled orders had a combined value of **₹1,64,42,953**. This figure shows the value of orders that did not go through. It doesn't tell us how much revenue could have been recovered.

To investigate further, I'd start with locations that have both a high cancellation rate and a large number of cancellations. I set a minimum of 100 orders for the cancellation ranking so that a handful of orders wouldn't put a small location at the top.

### BTM led the named restaurant locations

Restaurants in BTM accounted for 16,123 completed orders worth **₹1,33,91,974**. Another 14,403 completed orders had an unverified restaurant location. I kept those orders in the overall revenue total and treated their location as unknown when comparing areas.

## Report pages

| Page | What I used it for |
| --- | --- |
| Executive Overview | Track orders, revenue, customers and average order value over time. |
| Customer Analysis | Find the highest-spending customers and compare repeat purchasing by month. |
| Restaurants | Compare cuisines, restaurant ratings and price categories. |
| Delivery and Operations | Review delivery times, delayed orders and cancellation rates by location. |
| Revenue and Sales Analysis | Compare monthly sales, order value ranges and demand by day of the week. |
| Geographical Analysis | Compare restaurant locations by revenue, order volume and average rating. |

## How I built the report

I imported four worksheets from `dataset.xlsx` into Power BI Desktop. In Power Query, I set column types, split the cuisine field to identify the primary cuisine, cleaned restaurant names and locations, and grouped restaurants by price category.

### Data Model

![Data Model](Screenshots/Data_Model.png)

I used a star schema with one row per order in `Orders`. The other three tables filter orders through one-to-many relationships.

| Table | Connected to | Purpose |
| --- | --- | --- |
| `Customers[CustomerID]` | `Orders[CustomerID]` | Customer segments and repeat purchases |
| `Restaurants[RestaurantID]` | `Orders[RestaurantID]` | Restaurant, cuisine and location comparisons |
| `DateTable[Date]` | `Orders[OrderDate]` | Monthly trends and year filters |

The model contains 28 DAX measures. The most important decision was how to count delayed orders. I treated them as completed sales and tracked delays separately for delivery performance.

```dax
Total Revenue =
CALCULATE(
    SUM(Orders[OrderValue]),
    Orders[OrderStatus] IN {"Delivered", "Delayed"}
)
```

Across the full dataset, this gives **₹14,84,71,541** in completed order value. Revenue here means the value of completed food orders. The dataset doesn't establish how much the delivery platform earned in commissions.

| Metric | Definition used in the report |
| --- | --- |
| Average order value | Completed order value divided by completed orders |
| Cancellation rate | Cancelled orders divided by all orders |
| Delayed order rate | Delayed orders divided by all orders |
| Repeat customer rate | Customers with at least two completed orders divided by customers with at least one completed order in the same period |

The time period matters for repeat purchases. A customer who placed one order in July and one in August counts as a repeat customer across both months combined, but doesn't count as a repeat customer in either month alone.

## Data quality and limitations

- **Signup dates.** I found 18,372 orders dated before the customer's recorded signup date. I kept them in the sales totals and used order dates for the repeat purchase trend. I'd verify the signup dates before using them for customer acquisition analysis.
- **Customer locations.** Some entries in `Customers[City]` contain ratings or review text. The customer table in this version still uses the original field. The geographical analysis uses restaurant locations, so it describes where restaurants are located, not where customers live.
- **Partial September data.** The growth card compares the two months before the latest month in the file. It ignores the year slicer. If the workbook is updated through a complete month, this calculation should be reviewed.

## Opening the report

1. Download `Food-Delivery-Analytics-Teal.pbix` and open it in Power BI Desktop.
2. Start with **Executive Overview** and choose a year to explore the monthly trends. The year slicers work independently on each page.
3. To inspect the cleaning steps, open **Transform data**, select **Restaurants** and review **Applied Steps**.

The PBIX contains the imported data, so you can explore the saved report without refreshing it. To refresh, you'll need the original `dataset.xlsx` workbook with the `Customers`, `Restaurants`, `Orders` and `DateTable` worksheets. In Power BI Desktop, go to **File → Options and settings → Data source settings**, select the Excel source and choose **Change Source** to point to your local copy.

## Acknowledgement

I used the food delivery tutorial in the [Sheryians Data Analysis Projects playlist](https://www.youtube.com/playlist?list=PLaldQ9PzZd9qL-Gziv4QSSjA7yZ03diHE) as a starting point. I expanded the analysis to look at repeat purchases, location-level cancellations and revenue growth when the latest month is incomplete.
