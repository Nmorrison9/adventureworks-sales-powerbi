# DAX Measures - AdventureWorks Sales Report

42 measures in the `Measure Table`. Built on Microsoft AdventureWorks sample data. Descriptions are a starting point: rewrite each in your own words before publishing.

| Measure | What it does | DAX |
|---|---|---|
| Quantity Sold | Total units sold. | `SUM( 'Sales Data'[OrderQuantity] )` |
| Quantity Returned | Total units returned. | `SUM( 'Returns Data'[ReturnQuantity] )` |
| Average Retail Price | Mean product price in the current filter. | `AVERAGE( 'Product Lookup'[ProductPrice] )` |
| Total Returns | Count of return records. | `COUNT( 'Returns Data'[ReturnQuantity] )` |
| Total Orders | Unique order numbers. | `DISTINCTCOUNT( 'Sales Data'[OrderNumber] )` |
| Total Customers | Unique customers who ordered. | `DISTINCTCOUNT( 'Sales Data'[CustomerKey] )` |
| Return Rate | Units returned / units sold; shows 'No Sales' when nothing sold. | `DIVIDE( [Quantity Returned], [Quantity Sold], "No Sales" )` |
| Bulk Orders | Orders with more than 1 unit. | `CALCULATE( [Total Orders], 'Sales Data'[OrderQuantity] > 1 )` |
| Weekend Sales | Orders placed on Saturday or Sunday. | `CALCULATE( [Total Orders], 'Calendar Lookup'[Weekend] = "Weekend" )` |
| Bike Returns | Returns for the Bikes category. | `CALCULATE( [Total Returns], 'Product Categories Lookup'[CategoryName] = "Bikes" )` |
| Bikes Return Rate | Return rate for Bikes only. | `CALCULATE( [Return Rate], 'Product Categories Lookup'[CategoryName] = "Bikes" )` |
| Bike Sales | Units sold in Bikes. | `CALCULATE( [Quantity Sold], 'Product Categories Lookup'[CategoryName] = "Bikes" )` |
| All Orders | Orders ignoring all filters (denominator). | `CALCULATE( [Total Orders], ALL( 'Sales Data' ) )` |
| % of All Orders | Current orders as a share of all orders. | `DIVIDE( [Total Orders], [All Orders] )` |
| All Returns | Returns ignoring all filters. | `CALCULATE( [Total Returns], ALL( 'Returns Data' ) )` |
| Overall Average Price | Average price ignoring filters (benchmark). | `CALCULATE( [Average Retail Price], ALL( 'Product Lookup' ) )` |
| % of All Returns | Current returns as a share of all returns. | `DIVIDE( [Total Returns], [All Returns] )` |
| High Ticket Orders | Orders for products priced above the overall average. | `CALCULATE( [Total Orders], FILTER( 'Product Lookup', 'Product Lookup'[ProductPrice] > [Overall Average Price] ) )` |
| Total Revenue | Sum of quantity x price, row by row (SUMX + RELATED). | `SUMX( 'Sales Data', 'Sales Data'[OrderQuantity] * RELATED( 'Product Lookup'[ProductPrice] ) )` |
| Average Revenue Per Customer | Revenue / customers. | `DIVIDE( [Total Revenue], [Total Customers] )` |
| Total Cost | Sum of quantity x cost, row by row. | `SUMX( 'Sales Data', 'Sales Data'[OrderQuantity] * RELATED( 'Product Lookup'[ProductCost] ) )` |
| Total Profit | Revenue minus cost. | `[Total Revenue] - [Total Cost]` |
| YTD Revenue | Revenue from Jan 1 to the current date. | `CALCULATE( [Total Revenue], DATESYTD('Calendar Lookup'[Date] ) )` |
| Previous Month Revenue | Revenue shifted back one month. | `CALCULATE( [Total Revenue], DATEADD('Calendar Lookup'[Date], -1, MONTH ) )` |
| Revenue Target | Previous month revenue + 10%. | `[Previous Month Revenue] * 1.1` |
| 10 Day Rolling Revenue | Revenue over the 10 days ending at the latest visible date. | `CALCULATE( [Total Revenue], DATESINPERIOD('Calendar Lookup'[Date], MAX( 'Calendar Lookup'[Date] ), -10, DAY ) )` |
| Previous Month Returns | Returns one month back. | `CALCULATE( [Total Returns], DATEADD( 'Calendar Lookup'[Date], -1, MONTH ) )` |
| Previous Month Orders | Orders one month back. | `CALCULATE( [Total Orders], DATEADD( 'Calendar Lookup'[Date], -1, MONTH ) )` |
| Previous Month Profit | Profit one month back. | `CALCULATE( [Total Profit], DATEADD( 'Calendar Lookup'[Date], -1, MONTH ) )` |
| Order Target | Previous month orders + 10%. | `[Previous Month Orders] * 1.1` |
| Profit Target | Previous month profit + 10%. | `[Previous Month Profit] * 1.1` |
| 90-Day  Rolling Profit | Profit over the 90 days ending at the latest visible date. | `CALCULATE( [Total Profit], DATESINPERIOD( 'Calendar Lookup'[Date], MAX( 'Calendar Lookup'[Date] ), -90, DAY ) )` |
| Full Name (Customer Detail) | Customer name when one is selected, else 'Multiple Customers'. | `IF( HASONEVALUE( 'Customer Lookup'[CustomerKey] ), MAX( 'Customer Lookup'[Customer Full Name (CC)] ), "Multiple Customers" )` |
| Total Orders (Customer Details) | Orders when one customer selected, else '-'. | `IF( HASONEVALUE( 'Customer Lookup'[CustomerKey] ), [Total Orders], "-" )` |
| Total Revenue (Customer Detail) | Revenue when one customer selected, else '-'. | `IF( HASONEVALUE( 'Customer Lookup'[CustomerKey] ), [Total Revenue], "-" )` |
| Revenue Target Gap | Revenue minus target. | `[Total Revenue] - [Revenue Target]` |
| Order Target Gap | Orders minus target. | `[Total Orders] - [Order Target]` |
| Profit Target Gap | Profit minus target. | `[Total Profit] - [Profit Target]` |
| Price Adjustment (%) Value | Slider value; 0 if nothing selected. | `SELECTEDVALUE('Price Adjustment (%)'[Price Adjustment (%)], 0)` |
| Adjusted Price | Average price x (1 + slider). | `[Average Retail Price] * (1+'Price Adjustment (%)'[Price Adjustment (%) Value])` |
| Adjusted Revenue | What-if revenue at the adjusted price. | `SUMX( 'Sales Data', 'Sales Data'[OrderQuantity] * [Adjusted Price] )` |
| Adjusted Profit | What-if revenue minus cost. | `[Adjusted Revenue] - [Total Cost]` |
