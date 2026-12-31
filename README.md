# Food Delivery Analytics

### Exploring Customer Behaviour and Delivery Performance

[![Live Dashboard](https://img.shields.io/badge/Live_Dashboard-D95232?style=for-the-badge&logo=github&logoColor=white)](https://shubhikhandelwal07.github.io/food-delivery-analytics/)
![Power BI](https://img.shields.io/badge/Power_BI-E6AC29?style=for-the-badge&logo=powerbi&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-287A56?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-374151?style=for-the-badge&logo=javascript&logoColor=white)

How does delivery time influence customer satisfaction?
How frequently do customers return, and how often are
promotional offers used?

I explored these questions through **1,000 simulated food delivery
orders across 25 restaurants and six Indian cities**, covering
January to June 2026.

The project combines Power BI reporting with an interactive
web dashboard to examine purchasing behaviour, delivery delays
and operational performance.

[Live Dashboard](https://shubhikhandelwal07.github.io/food-delivery-analytics/) ·
[Power BI Template](powerbi/Food_Delivery_Analytics.pbit) ·
[DAX Measures](powerbi/Measures.dax) ·
[Dataset](data/Food_Delivery_PowerBI_Dataset.xlsx) ·
[Presentation](docs/Food_Delivery_Insights.pptx)

---

## Dashboard Preview

### Interactive Web Dashboard

[![Food Delivery Dashboard](./docs/orders.png)](./docs/orders.png)

| Power BI Report | Delivery Performance |
|:---:|:---:|
| [![Power BI](./docs/power-bi.png)](./docs/power-bi.png) | [![Delivery Analytics](./docs/delivery.png)](./docs/delivery.png) |

*Click any preview to view it in full resolution.*

---

## Performance Overview

| Key Performance Indicator | Result |
|---|---:|
| Total Orders | 1,000 |
| Total Order Value | ₹4,39,893 |
| Completed Order Value | ₹4,13,000 |
| Order Completion Rate | 93.70% |
| Late Delivery Rate | 6.72% |
| Average Delivery Time | 28.66 minutes |
| Repeat Customer Rate | 94.95% |
| Promotion Usage Rate | 58.06% |
| Average Customer Rating | 4.09 / 5 |

## Key Findings

### Delivery delays and customer satisfaction

Late deliveries received an average rating of **2.98 out of 5**,
compared with **4.17 for on-time deliveries**.

The 1.19-point difference suggests that delivery reliability
is worth investigating further when evaluating customer
satisfaction.

### Order value and purchasing patterns

Total order value declined by **22.6% between March and April**.

Order volume decreased from 197 to 149, while average order
value increased from ₹434.77 to ₹444.64. The decline was
therefore primarily associated with fewer orders.

### Customer retention

Of the 198 active customers, **188 placed at least two orders**
during the six-month observation period.

### Promotional offers

544 completed orders included a discount, accounting for
**₹24,484 in total discounts**. Evaluating whether these offers
generated additional purchases would require further analysis.

---

## Dashboard Structure

| Report Page | Analysis |
|---|---|
| Orders | Monthly trends, city-wise performance, cuisine preferences and payment methods |
| Delivery | Delivery duration, cancellations, delays and customer ratings |
| Customers & Offers | Repeat purchases, promotional usage and customer engagement |

[Explore Customer Analytics](./docs/customers.png)

## Data Modelling and DAX

The Power BI report uses a relational model connecting
seven tables and **20 DAX measures**.

| Table | Purpose |
|---|---|
| Orders | Transaction and order-level metrics |
| Order_Items | Individual products within each order |
| Customers | Customer information |
| Restaurants | Restaurant and cuisine details |
| Delivery_Zones | Geographical information |
| Promotions | Discount and promotional details |
| Date_Table | Time-based analysis |

The dataset contains 2,599 individual order-item records.
Order values are calculated at the order level to avoid
double-counting transactions containing multiple items.

[View DAX Measures](powerbi/Measures.dax)

## Technology Stack

`Power BI` `DAX` `Microsoft Excel` `JavaScript` `HTML` `CSS`

## Explore the Project

### Interactive Dashboard

Open the [live dashboard](https://shubhikhandelwal07.github.io/food-delivery-analytics/)
or launch `index.html` locally in a browser.

Filter by city and month, switch between report pages
and explore individual performance indicators.

### Power BI

1. Download the Power BI template from the repository.
2. Open the `.pbit` file in Power BI Desktop.
3. Allow the embedded queries to load.
4. Explore the report pages and DAX measures.

## Data and Limitations

All transactions, restaurants and customers are simulated.

The analysis demonstrates business intelligence techniques
using fictional data. Observed relationships do not establish
causation or represent the performance of an actual delivery
platform.

Order value represents food subtotals before fees and discounts.
It should not be interpreted as platform revenue.

---

**Shubhi Khandelwal**  
B.Tech Artificial Intelligence & Data Science · NMIMS Indore

[LinkedIn](https://www.linkedin.com/in/shubhi-khandelwal-a6811636a/) ·
[GitHub](https://github.com/Shubhikhandelwal07)
