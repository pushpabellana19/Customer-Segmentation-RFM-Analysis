# Customer Segmentation using RFM Analysis and K-Means Clustering

## Project Overview
This project focuses on customer segmentation using **RFM (Recency, Frequency, Monetary) Analysis** and **K-Means Clustering**. It analyzes customer purchasing behavior and groups customers into meaningful segments to support better business decisions.

## Objectives
- Analyze customer purchasing patterns.
- Calculate Recency, Frequency, and Monetary values.
- Apply K-Means clustering to identify customer segments.
- Visualize customer distribution and segment performance.
- Build an interactive dashboard for better understanding.

## Tools and Technologies
- Python
- Google Colab
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Plotly
- HTML, CSS and JavaScript

## Dataset
**Online Retail Dataset** – UCI Machine Learning Repository.

The dataset contains online retail transactions, including invoice details, product information, quantities, prices, customer IDs, and countries.

## Project Workflow
1. Data loading and exploration
2. Data cleaning and preprocessing
3. RFM feature calculation
4. Data transformation and standardization
5. Optimal cluster evaluation using Elbow Method and Silhouette Score
6. Customer segmentation using K-Means
7. Data visualization and dashboard creation

## Customer Segments

| Segment | Number of Customers | Percentage |
|---|---:|---:|
| High-Value Active Customers | 1,666 | 38.4% |
| Low-Engagement Customers | 2,672 | 61.6% |
| **Total** | **4,338** | **100%** |

## Key Findings
- A total of 4,338 customers were analyzed.
- Customers were grouped into two segments using K-Means clustering.
- High-value customers showed higher average purchase frequency and spending.
- Low-engagement customers represented a larger share of the customer base.

## Interactive Dashboard
An interactive dashboard was developed using Plotly and GridStack.js. It includes:
- Customer segmentation KPIs
- Customer distribution charts
- Average Recency, Frequency, and Monetary comparisons
- Movable and resizable chart panels

Open `customer_segmentation_dashboard.html` in a web browser to view the dashboard.

## Business Recommendations
- Provide loyalty rewards and personalized offers to high-value customers.
- Use targeted discounts and re-engagement campaigns for low-engagement customers.
- Develop customer-focused marketing strategies to improve retention.

## Project Files
- `customer_segmentation.ipynb` – Complete Python analysis and implementation.
- `customer_segmentation_dashboard.html` – Interactive dashboard.
- `rfm_scores.csv` – Calculated RFM scores.
- `customer_segments.csv` – Customer segment details.

## Conclusion
This project demonstrates how RFM Analysis and K-Means Clustering can be used to understand customer behavior and identify useful customer segments for business decision-making.
