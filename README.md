# Financial-Performance-Dashboard


### [ View the Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/yourprofile/viz/yourdashboard)
<!-- 🔴 IMPORTANT: Replace the link above with your actual Tableau Public link! -->

![Dashboard Screenshot](<INSERT_LINK_TO_A_FULL_DASHBOARD_SCREENSHOT_HERE>)
<!-- 💡 TIP: Upload a screenshot of your final dashboard to your repository and replace the text above with its link. -->

---

## 1. Project Overview

This project presents a comprehensive financial performance dashboard built using Tableau. The primary objective is to provide stakeholders with a clear and interactive tool to analyze key business metrics across different countries, market segments, and products. The dashboard tracks performance indicators such as sales, profit, cost of goods sold (COGS), and the impact of discounts, enabling data-driven strategic decisions.

### Key Business Questions Addressed:
*   Which countries are the most profitable, and which are underperforming despite high sales?
*   Are there seasonal trends in sales and profit that we can leverage?
*   How do different discount strategies affect sales volume and overall profitability?
*   Which product lines and market segments are the primary drivers of revenue and profit?

---

## 2. Data Source & Preparation

*   **Data Source:** The analysis is based on the "Financials" sample dataset provided by Microsoft, containing 700 records of sales transactions.
*   **Data Cleaning & Verification:** Initial data exploration was conducted to ensure data integrity. Key steps included:
    *   Verifying that date fields (`Date`, `Month Number`, `Year`) were correctly interpreted by Tableau.
    *   Confirming numerical data types for all financial metrics (`Sales`, `Profit`, `COGS`, etc.).
    *   Ensuring categorical data (`Segment`, `Country`, `Product`) had consistent values.

### Calculated Fields Created
To enhance the analysis, several key calculated fields were created to measure performance:

1.  **Profit Margin:** Measures the profitability of sales revenue.
    ```tableau
    SUM([Profit]) / SUM([Sales])
    ```
2.  **COGS to Sales Ratio:** Indicates the percentage of revenue consumed by the cost of goods sold.
    ```tableau
    SUM([COGS]) / SUM([Sales])
    ```
3.  **Discount Impact:** Calculates the total discount as a percentage of gross sales to measure the effectiveness of the discount strategy.
    ```tableau
    SUM([Discounts]) / SUM([Gross Sales])
    ```

---

## 3. Dashboard Design & Key Visualizations

The dashboard is organized into four key analytical sections to provide a holistic view of the company's financial health.

### KPI Overview
*   **Description:** A set of KPI cards at the top provides an at-a-glance summary of Total Sales, Total Profit, and Total Discounts. These figures update dynamically based on the user's filter selections.

### Geographic Performance Analysis
*   **Visualization:** A Bar Chart showing `Sales` by `Country`, with bars colored by `Profit`.
*   **Insight:** This chart quickly reveals that while the **USA** generates the highest sales, **Germany** and **France** are significantly more profitable, suggesting higher margins or lower operational costs. **Mexico**, on the other hand, shows high sales but worryingly low profit.
*   **Business Action:** This prompts a strategic review of pricing and cost structures in underperforming regions like Mexico.

### Temporal (Time-Series) Analysis
*   **Visualization:** A Dual-Axis Line Graph tracking `Sales` and `Profit` over time (`Month` and `Year`), with lines colored by `Segment`.
*   **Insight:** A distinct seasonal pattern emerges, with sales and profit consistently peaking in the fourth quarter (October-December). The "Government" segment is the largest but most volatile contributor.
*   **Business Action:** This insight allows for proactive planning, such as increasing inventory and launching targeted marketing campaigns in Q3 to prepare for the Q4 rush.

### Product & Discount Strategy Analysis
*   **Visualization:** A Heat Map showing `Sales` intensity across `Product` and `Discount Band`.
*   **Insight:** The heat map clearly shows that the "High" discount band drives the most sales volume, especially for the 'Paseo' and 'VTT' products. However, this often correlates with lower overall profit margins for those transactions.
*   **Business Action:** This provides a basis for optimizing the discount strategy. The business can now test whether a slightly lower "High" discount could maintain strong sales while significantly improving profitability.

---

## 4. Interactivity Features

The dashboard is designed for user-driven exploration, empowering stakeholders to ask and answer their own questions. Key interactive features include:

*   **Date Range Filter:** A slider that allows users to narrow the analysis to a specific time period, from a single month to multiple years.
*   **Categorical Filters:** Dropdown filters for `Country`, `Segment`, and `Product` that update all visualizations on the dashboard simultaneously.
*   **Cross-Filtering (Actions):** (Optional, but good to mention if you added it) Clicking on a country in the bar chart filters the entire dashboard to show data only for that country, enabling a seamless deep-dive analysis.
*   **Hover-over Tooltips:** Detailed tooltips on each chart provide precise figures and additional context without cluttering the main view.

---

## 5. Conclusion & Recommendations

This financial performance dashboard successfully translates raw transactional data into a strategic decision-making tool.

### Key Takeaways:
1.  **Focus on Profitability, Not Just Revenue:** High-sales regions are not always the most profitable. A deeper look into operational efficiency in markets like Germany is recommended.
2.  **Leverage Seasonality:** The predictable Q4 sales peak is a major opportunity that should be a cornerstone of the annual marketing and operational strategy.
3.  **Optimize Discounting:** The current discount strategy is effective for driving volume but needs refinement to protect profit margins. A/B testing alternative discount levels is the recommended next step.

---

## 6. Project Files & Access

*   **Interactive Dashboard:** [Link to Tableau Public](https://public.tableau.com/app/profile/yourprofile/viz/yourdashboard) <!-- 🔴 Replace this link again -->
*   **Tableau Workbook (`.twbx`):** Located in the `/tableau/` folder.
*   **PDF Report:** A presentation-style summary is available in the `/report/` folder.
*   **Dataset:** The original Excel file is in the `/data/` folder.
