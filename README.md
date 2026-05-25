# Predictive Customer Lifetime Value (CLV) & Customer Segmentation
*A portfolio-ready data analysis project using transactional chocolate sales data*

## Project Overview
This project analyzes a large retail transaction dataset to understand customer purchasing behavior, estimate future customer value, and identify high-potential customer groups for targeted marketing.

### Business Context
- The dataset represents chocolate sales transactions across multiple customers, stores, and products.
- The core business challenge is to move from descriptive reporting to **predictive customer management**:
  - identify which customers are likely to stay active,
  - estimate how much revenue they may generate,
  - and segment them into actionable groups for retention and growth.

### Purpose of the Analysis
- Measure customer retention patterns over time.
- Predict short-term customer lifetime value (CLV).
- Build customer segments that support marketing prioritization and budget allocation.
- Translate model outputs into business actions.

### Expected Outcomes
- A clearer view of customer retention and churn risk.
- Estimated 3-month CLV for each customer.
- Actionable customer segments with different marketing strategies.
- A data-driven framework that can support revenue planning and campaign design.

## Dataset Description
### Source
- **Kaggle Chocolate Sales Dataset (2023–2024)**

### Size and Structure
- **1,000,000 transaction rows**
- **11 transactional features**
- Customer-level modeling produced an RFM table for **50,000 customers**

### Main Features
| Feature | Type | Description |
|---|---:|---|
| order_id | object | Unique transaction identifier |
| order_date | datetime | Date of purchase |
| product_id | object | Product identifier |
| store_id | object | Store identifier |
| customer_id | object | Customer identifier |
| quantity | int | Units purchased |
| unit_price | float | Price per unit |
| discount | float | Discount applied |
| revenue | float | Transaction revenue |
| cost | float | Transaction cost |
| profit | float | Transaction profit |

### Data Cleaning and Preprocessing
- Standardized column names to **snake_case**
- Converted `order_date` to a proper datetime format
- Checked data integrity before modeling
- Built customer-level RFM features from transaction data
- Extended the observation window to **2025-04-30** to produce more realistic activity probabilities

### Data Quality Notes
- The main transactional fields were fully populated in the notebook output.
- The notebook does not document a separate duplicate-removal step, so duplicate handling should be considered a potential follow-up validation item.

## Key Insights and Findings
### 1) Retention Patterns
- Cohort analysis was used to measure how customer retention changes over time.
- The retention heatmap shows that repeat purchasing is relatively strong across cohorts, which supports the use of lifetime-value modeling.
- This helps identify where retention starts to weaken and where lifecycle campaigns may be needed.

### 2) Probability of Customer Activity
- A BG/NBD model estimated the probability that each customer is still active.
- With the extended observation window, the average probability of being active was **0.7857**.
- The distribution ranged from **0.0009** to **0.9579**, indicating meaningful variation in churn risk across customers.

### 3) Forward Purchase Behavior
- The model estimated the expected number of purchases over the next 90 days.
- These forecasts can support inventory planning, demand estimation, and campaign timing.

### 4) Customer Value
- The Gamma-Gamma model estimated expected average spend for repeat customers.
- The 3-month CLV calculation used a **1% monthly discount rate** to convert future revenue into present value.
- High-CLV customers were concentrated in a relatively small number of segments, which makes prioritization practical.

### 5) Customer Segmentation
- Gaussian Mixture Modeling (GMM) was used to segment customers based on **probability of being active** and **3-month CLV**.
- **BIC selected 5 clusters** as the optimal segmentation structure.
- The final segments were labeled as:
  - **Need Attention**
  - **Lost**
  - **Loyal Customers**
  - **Promising**
  - **Lower Customers**

### 6) Strategic Business Findings
- **Promising** customers contributed the largest share of predicted value, accounting for **42% of total CLV**.
- **Loyal Customers** contributed **34%** of total predicted value.
- **Loyal Customers** had the highest average CLV per person, making them the most efficient long-term group.
- Revenue and profit followed a similar pattern across segments, with **Promising** customers leading overall performance.
- The **Promising** and **Loyal Customers** segments were the backbone of the business across store types and product categories.

### Recommended Visuals
- Cohort retention heatmap
- Probability of being active vs. 3-month CLV scatterplot
- GMM BIC curve for cluster selection
- Segment share of CLV
- Revenue and profit by customer segment

## Modeling Approach and Results
### 1) Cohort Analysis
- **Goal:** Understand retention over time.
- **Method:** Monthly cohort creation based on first purchase month.
- **Output:** Retention matrix and heatmap for cohort comparison.

### 2) BG/NBD Model
- **Goal:** Estimate customer activity probability and future purchase frequency.
- **Features used:** Recency, Frequency, and Customer Age (T)
- **Result:** Produced individual `prob_active` scores and 90-day purchase forecasts.

### 3) Gamma-Gamma Model
- **Goal:** Predict expected average monetary value for repeat customers.
- **Features used:** Frequency and monetary value
- **Result:** Generated expected average spend per customer and supported CLV estimation.

### 4) CLV Estimation
- **Goal:** Calculate 3-month customer lifetime value.
- **Method:** Combined expected purchase frequency, expected spend, and a 1% monthly discount rate.
- **Result:** Ranked customers by expected future value.

### 5) GMM Clustering
- **Goal:** Group customers into actionable value segments.
- **Features used:** Scaled `prob_active` and `clv_3M`
- **Model selection:** BIC evaluation across multiple cluster counts
- **Final model:** 5-cluster GMM
- **Result:** Business-friendly segments for targeting, retention, and budget planning

### Performance Summary
| Component | Result |
|---|---|
| Activity Probability | Mean = 0.7857 after extending the observation window |
| 90-Day Forecast | Customer-level expected purchase counts generated |
| CLV Horizon | 3 months |
| Discount Rate | 1% per month |
| Optimal Cluster Count | 5 |
| Best Performing Segment | Promising (highest total CLV and revenue) |
| Most Efficient Segment | Loyal Customers (highest average CLV per person) |

## Final Conclusions
This project demonstrates how transactional sales data can be transformed into a practical customer value framework.

### Overall Impact
- Moved the analysis from transaction reporting to predictive customer intelligence.
- Identified which customers are most valuable now and in the near future.
- Converted model outputs into segment-level business strategy.

### Key Recommendations
- Prioritize retention and upsell campaigns for **Promising** and **Loyal Customers**.
- Use average CLV as a reference point for marketing budget ceilings.
- Design low-cost win-back campaigns for **Need Attention** and **Lost** customers.
- Track retention, CLV, and segment movement over time to measure campaign effectiveness.

### Limitations
- The dataset appears synthetic, so real-world business validation may differ.
- No explicit holdout-based model evaluation is reported in the notebook.
- Duplicate handling is not documented separately in the notebook.
- The extended observation window is a modeling choice intended to stabilize churn estimates.

### Future Improvements
- Add train/test validation for CLV forecasts.
- Calibrate models with real campaign or acquisition-source data.
- Compare GMM with other segmentation approaches.
- Track segment migration over time to measure retention improvement.
- Include uplift or response modeling for next-best-action targeting.

---

**Project Type:** Data Analysis, Customer Analytics, Predictive Modeling, Segmentation  
**Tools Used:** Python, pandas, NumPy, Matplotlib, Seaborn, lifetimes, scikit-learn
