# E-commerce Sales & Marketing Performance Analytics

## Project Overview

This project analyzes e-commerce transactional and marketing data to evaluate sales performance, revenue concentration, product performance, and refund behavior.

Using Python-based exploratory data analysis, the project aims to identify key revenue drivers, assess business concentration risks, and generate actionable insights for sales and marketing strategies.

## Dataset

The project uses six relational datasets covering e-commerce activities from March 2012 to March 2015.

| Dataset | Records |
|---|---:|
| Website Sessions | 472,871 |
| Orders | 32,313 |
| Order Items | 40,025 |
| Refund Records | 1,731 |
| Product Lines | 4 |

The datasets include transactional records, customer acquisition sources, product information, website behavior, and refund transactions.

## Business Questions

- Which marketing channels contribute the most sales revenue?
- How does sales performance evolve over time?
- Are there recurring seasonal patterns in sales performance?
- Which products contribute the most to sales volume and net sales?
- How do refunds affect revenue across product lines and periods?

## Tools & Technologies

- **Python:** Data processing and exploratory data analysis
- **Pandas:** Data cleaning, transformation, merging, and aggregation
- **NumPy:** Numerical computation
- **Matplotlib & Seaborn:** Data visualization

## Analytical Approach

### 1. Data Preparation

- Dataset profiling and duplicate detection
- Data type standardization and missing-value handling
- Integration of order, product, session, and refund datasets
- Construction of analytical metrics

### 2. Marketing Channel Analysis

- Revenue contribution by acquisition source
- Pareto analysis of revenue concentration
- Assessment of channel dependency

### 3. Sales Performance Analysis

- Monthly sales trends and growth rates
- Seasonal pattern identification
- Historical sales performance comparison

### 4. Product Performance Analysis

- Product-level sales volume and revenue contribution
- Comparative analysis across product lines
- Revenue concentration after accounting for refunds

### 5. Refund Analysis

- Refund trends across products and periods
- Monthly refund rates
- Assessment of potential revenue leakage

## Preliminary Findings

### 1. Marketing Channel Concentration

Google Search accounted for approximately **65.83% of recorded sales revenue**, indicating substantial revenue concentration in a single identified acquisition source.

This highlights the importance of monitoring channel dependency and evaluating acquisition effectiveness beyond revenue contribution.

### 2. Product Portfolio Concentration

The Original Mr. Fuzzy contributed approximately **53.85% of net sales** during the period when all four product lines were available.

This suggests that the business should closely monitor the performance of its leading product alongside opportunities to strengthen other product lines.

### 3. Seasonal Sales Patterns

Historical sales data showed recurring year-end peaks, suggesting potential opportunities for seasonal inventory planning and marketing campaigns.

### 4. Refund Behavior

Refund rates fluctuated across products and periods, highlighting the importance of monitoring refund-related revenue adjustments alongside headline sales metrics.

## Business Implications

- Monitor revenue concentration across marketing channels and product lines.
- Evaluate acquisition effectiveness using conversion and cost-related metrics.
- Incorporate seasonal sales patterns into operational planning.
- Monitor product-level refund behavior to identify potential revenue leakage.

## Project Status

**Work in Progress**

This project was developed from a course-based analytics case study and is being extended into an independent data analytics portfolio project.

Planned enhancements include:

- Metric validation and data quality improvements
- Product profitability and gross margin analysis
- Website conversion funnel analysis
- Device and acquisition channel performance
- SQL-based analytical workflows
- Interactive Power BI dashboards

## Author

**Nguyen Van Trang**

Data Analytics | Banking & Finance | Data Science

