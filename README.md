# Food Delivery Analytics

**Shubhi Khandelwal** · Power BI, DAX, Excel and JavaScript

How often do customers come back, and what happens to ratings when food arrives late? I explored 1,000 simulated orders from 25 restaurants across six Indian cities between January and June 2026.

[Dashboard source](index.html) · [Power BI template](powerbi/Food_Delivery_Analytics.pbit) · [DAX measures](powerbi/Measures.dax) · [Presentation](docs/Food_Delivery_Insights.pptx) · [Workbook](data/Food_Delivery_PowerBI_Dataset.xlsx)

![Orders dashboard showing monthly food subtotals, restaurant cities, cuisine and payment choices](docs/orders.png)

## What stood out

- **Order value fell 22.6% from March to April.** Orders dropped from 197 to 149, while average order value rose from ₹434.77 to ₹444.64.
- **Late deliveries averaged 2.98 stars**, compared with 4.17 for on-time deliveries. The gap suggests investigating delays. The data alone cannot explain the difference in ratings.
- **188 of 198 active customers ordered at least twice.** This six-month repeat rate depends on the selected period. A monthly rate counts customers with two or more completed orders in that month.
- **544 deliveries included a discount.** Discounts totalled ₹24,484. Measuring whether an offer generated extra orders would require a comparison group.

[Delivery view](docs/delivery.png) · [Customers and offers](docs/customers.png)

## Explore locally

Open **index.html** in a browser. No server or installation is needed. Pick a city and month, then switch between Orders, Delivery and Customers & offers. Charts marked “All cities” or “All six months” retain the comparison group. Reset clears the filters.

Open **powerbi/Food_Delivery_Analytics.pbit** in Power BI Desktop and let the embedded queries load. Save a local PBIX copy. The template uses native visuals and page-level filters. The web version has its own JavaScript calculations, illustrated headers and theme switcher. Both use a snapshot of the same data. Editing the workbook will not refresh either snapshot.

## How the numbers work

| Metric | Calculation | Jan–Jun |
|---|---|---:|
| Total order value | Food subtotal before fees and discounts, including cancellations | ₹4,39,893 |
| Completed order value | Food subtotal for Delivered and Late | ₹4,13,000 |
| Completion | 937 completed / 1,000 placed | 93.70% |
| Late delivery | 63 late / 937 completed | 6.72% |
| Average delivery time | Mean minutes across completed orders | 28.66 |
| Discount usage | 544 discounted / 937 completed | 58.06% |

The dataset treats **Late** as delivered late and **Delivered** as on time. Order value does not measure platform revenue. City refers to the restaurant. All customers and transactions are fictional.

The model links Orders to Customers, Restaurants, Delivery_Zones, Promotions and Date_Table. Order_Items contains 2,599 lines. I calculate order totals on Orders so a multi-item basket contributes its value once.

## Checks

The web report was tested at 390 and 1,366 pixels across 147 combinations of view, city and month. The template's embedded rows, relationships and field references were checked programmatically. Power BI Desktop rendering remains unverified.
