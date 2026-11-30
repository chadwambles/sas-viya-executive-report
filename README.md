# SAS Viya Executive Report: Superstore Discount Analysis

A 16-page executive report built in SAS Viya Visual Analytics on the Sample Superstore dataset. Built as a course final project and used to cover as much of the tool as possible: 30 distinct techniques across data preparation, visualization and interactivity.

![Executive dashboard](images/01-executive-dashboard.png)

**[Read the full 16-page report (PDF)](report/SAS_Viya_Executive_Report.pdf)**

## What it answers

Why does a business with $2.3M in sales keep a 12.5 percent profit margin, and what should it change?

**Answer:** profit falls off a cliff at a 20 percent discount. Lines discounted above 20 percent (13.9 percent of all order lines) lost $135,376. The fix is a pricing rule, not a product or territory change.

## Dataset

- Sample Superstore, 9,994 order lines, 21 source columns, January 2017 through December 2020
- Provided with the course, so the data file is not included in this repo
- No external data was added

## Techniques used

| Area | Techniques |
| --- | --- |
| Data preparation | Source table edits, format fixes, calculated items, calculated aggregated measure, custom categories, geography item, hierarchies, saved data view |
| Objects | Key values, butterfly chart, dot plot, dual axis time series, step plot, geo map, list table, crosstab, box plot, donut chart, word cloud, dual axis bar chart, data-driven content |
| Interactivity | Page prompts, dynamic text, object filter, common filter, data source filter, automatic one-way filters, drill-down, advanced rank, display rules, hidden role |

### Derived data items

| Item | Type | Definition |
| --- | --- | --- |
| Order Processing Days | Calculated item | Ship Date minus Order Date |
| Profit Margin | Aggregated measure | `Sum[_ByGroup_]('Profit'n) / Sum[_ByGroup_]('Sales'n)` |
| Discount Band | Custom category | No Discount, Standard 1-20%, Deep 21-40%, Extreme over 40% |
| Shipping Speed | Custom category | Economy or Expedited, from Order Processing Days |
| Product Hierarchy | Hierarchy | Category, Sub-Category, Product Name |
| State Geography | Geography item | Name lookup against US State Names |

## Report pages

1. Table of Contents
2. Executive Dashboard
3. Business Context and Objectives
4. Data Preparation Evidence
5. Calculated Items, Hierarchies and Custom Categories
6. Report Configuration and Interactivity
7. KPI Objects Analysis
8. Comparison Visualizations
9. Time-Based Analysis
10. Geographic Analysis
11. Detail-Level Analysis
12. Advanced Visualization Analysis
13. Hierarchy, Rank and Filter Demonstrations
14. Key Findings
15. Executive Recommendations
16. Technique Coverage and Reflection

## Selected pages

**Hierarchy on rows, custom category on columns, aggregated margin in the cells**

![Crosstab](images/03-crosstab-hierarchy-custom-category.png)

**Butterfly chart and dot plot**

![Comparison page](images/04-butterfly-and-dot-plot.png)

**Dual axis time series and step plot**

![Time page](images/05-time-series-and-step-plot.png)

**Geo map**

![Geographic page](images/06-geo-map.png)

**Box plot, donut, word cloud, dual axis bar**

![Advanced visuals](images/08-advanced-visuals.png)

**Custom category, advanced rank with object filter, drill-down hierarchy**

![Hierarchy, rank and filter page](images/09-hierarchy-rank-filter.png)

## Key findings

| Discount band | Profit margin | Profit |
| --- | --- | --- |
| No Discount | 29.5% | $320,988 |
| Standard 1-20% | 11.9% | $100,785 |
| Deep 21-40% | -15.3% | -$35,817 |
| Extreme over 40% | -77.4% | -$99,559 |

- **The threshold is 20 percent.** Every discount level at or below it is profitable and every level above it loses money.
- **Four states carry most of it.** Texas, Ohio, Pennsylvania and Illinois lose a combined $70,869 and discount at roughly four times the rate of the other states.
- **The loss-making sub-categories are not bad products.** Tables and Bookcases are profitable when they are not deeply discounted.

These are margins from the same transactions, not the result of a controlled change. Discount depth predicts loss in this data. It does not prove cause.

## Lessons from the build

- **A visual that renders is not a visual that is correct.** The first geography lookup (Country or Region Names) matched about 2 percent of rows with no error. US State Names fixed it.
- **Formats are inherited.** Order Processing Days took a date format from its source columns and displayed as dates in 1960 until it was set to a plain number.
- **Margin must be aggregated.** Averaging row-level margins weights a $5 order the same as a $5,000 one.
- **PDF export is a snapshot.** It clips content past one page and does not render data-driven content.

## Tools

SAS Viya Visual Analytics

## Author

Chad Wambles. More projects at [chadtheanalyst.com](https://chadtheanalyst.com).
