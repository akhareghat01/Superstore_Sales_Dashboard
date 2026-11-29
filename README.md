# Superstore Sales Dashboard

A two-page business intelligence dashboard designed to explore
Superstore sales, profitability, regional performance, product
performance, and customer sales insights.

## Project Overview

The **Superstore Sales Dashboard** presents key business metrics and
visual analysis in an interactive, easy-to-understand format. It is
organized into two report pages:

1.  **Sales Performance Dashboard** -- focuses on overall sales, profit,
    orders, quantity, category contribution, regional sales, and monthly
    sales trends.
2.  **Product Performance Dashboard** -- focuses on sub-category sales,
    category-wise profit, top products, and top customers by sales.

The dashboard helps users identify sales patterns, compare category and
regional performance, and understand which products and customers
contribute to sales.

## Dashboard Preview

### Page 1 -- Sales Performance

![Sales Performance
Dashboard](Superstore_Sales_Dashboard%20page%201.png)

**Key visuals and KPIs** - Total Sales - Total Profit - Total Orders -
Total Quantity - Sales by Category (donut chart) - Sales by Region
(column chart) - Monthly Sales Trend (line chart)

### Page 2 -- Product Performance

![Product Performance
Dashboard](Superstore_Sales_Dashboard%20page%202.png)

**Key visuals** - Sales by Sub-Category (horizontal bar chart) - Profit
by Category (column chart) - Top 10 Products by Sales - Top 10 Customers
by Sales

## Dashboard Pages at a Glance

  -----------------------------------------------------------------------
  Page                    Focus                   Business questions
  ----------------------- ----------------------- -----------------------
  Page 1: Sales           Overall business and    How much sales and
  Performance             time/region/category    profit were generated?
                          analysis                Which category and
                                                  region contributed
                                                  most? How did sales
                                                  change month by month?

  Page 2: Product         Product, sub-category,  Which sub-categories
  Performance             and customer analysis   and products lead
                                                  sales? Which category
                                                  generates the most
                                                  profit? Which customers
                                                  rank highest by sales?
  -----------------------------------------------------------------------

## Workflow

``` mermaid
flowchart TD
    A([Start]) --> B[Load Superstore dataset]
    B --> C[Inspect and prepare data]
    C --> D[Create data model and required measures]
    D --> E[Build Page 1: Sales Performance]
    E --> F[Build Page 2: Product Performance]
    F --> G[Format visuals and validate figures]
    G --> H([Publish or present dashboard])
```

## Page 1 -- Sales Performance Flowchart

``` mermaid
flowchart TD
    A([Sales data]) --> B[Calculate key performance indicators]
    B --> C[Analyze sales by category]
    B --> D[Compare sales by region]
    B --> E[Track monthly sales]
    C --> F[Review category contribution]
    D --> G[Identify regional performance]
    E --> H[Identify monthly trends]
    F --> I[Sales performance insights]
    G --> I
    H --> I
```

## Page 2 -- Product Performance Flowchart

``` mermaid
flowchart TD
    A([Product and sales data]) --> B[Aggregate sales and profit]
    B --> C[Compare sub-category sales]
    B --> D[Compare profit by category]
    B --> E[Rank products by sales]
    B --> F[Rank customers by sales]
    C --> G[Product performance insights]
    D --> G
    E --> G
    F --> G
```

## Key Business Insights Supported by the Dashboard

The report visuals make it possible to: - Monitor overall sales, profit,
order volume, and quantity. - Compare the contribution of Technology,
Office Supplies, and Furniture. - Compare sales across the South, East,
Central, and West regions. - Review monthly sales movement throughout
the year. - Identify high-performing sub-categories and products. -
Compare category-level profitability. - Identify the customers with the
highest sales.

> **Note:** The dashboard screenshots show the visual layout and
> displayed metrics. Specific business conclusions should be confirmed
> against the underlying dataset and report filters before being used
> for business decisions.

## Tools and Technologies

-   **Microsoft Power BI** -- dashboard creation and data visualization.
-   **DAX** -- calculations and KPI measures, where used in the report.
-   **Power Query** -- data preparation and transformation, where used
    in the report.
-   **Superstore dataset** -- source data for sales and product
    analysis.

## Suggested Project Structure

``` text
Superstore-Sales-Dashboard/
│
├── README.md
├── Superstore_Sales_Dashboard page 1.png
├── Superstore_Sales_Dashboard page 2.png
└── Superstore_Sales_Dashboard.pbix
```

*Keep the screenshot and Power BI file names consistent with the files
in your repository. The `.pbix` file is optional if you choose not to
publish the report file.*

## How to Use

1.  Open the Power BI report (`.pbix`) in Microsoft Power BI Desktop.
2.  Select the **Sales Performance** page to review overall business
    performance.
3.  Select the **Product Performance** page to explore product and
    customer results.
4.  Use any report filters or slicers available in the Power BI file to
    refine the analysis.
5.  Hover over chart elements to inspect the values shown in the report.

## Future Improvements

-   Add interactive slicers for date, region, category, and
    sub-category.
-   Add year-over-year and month-over-month comparisons.
-   Include profit margin and average order value KPIs.
-   Add drill-through pages for detailed product and customer analysis.
-   Add tooltip pages for richer chart-level context.

## Author

**Armin Khareghat**

------------------------------------------------------------------------

If you find this project useful, feel free to explore the dashboard and
its visual insights.
