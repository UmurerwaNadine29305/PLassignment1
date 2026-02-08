# PLassignment1
TOPIC: Retail Sales Performance Analysis
Business Context
This project centers on a retail company operating across several geographic regions. The sales and marketing team conducts the analysis to gain a deeper understanding of sales performance and customer behavior within the retail sector.
Data Challenge
Although the company collects detailed sales data, management currently lacks clear insights into which products and customers contribute the most revenue in each region. Additionally, there is limited awareness of inactive customers, products without sales, and how sales evolve over time. Without proper analytical reporting, decisions related to inventory management and marketing strategies remain inefficient.
Expected Outcome
The goal of this analysis is to identify the best-performing products and customers, track sales trends over time, and categorize customers based on purchasing patterns. These insights will aid in optimizing inventory planning, targeting marketing campaigns more effectively, and enhancing sales strategies tailored to each region.
________________________________________
STEP 2 — Success Criteria
1️⃣  Top Products by Region (Ranking)
Window Function: RANK() or DENSE_RANK()
Determine the top five products in each region ranked by total sales revenue to highlight regional performance leaders.
________________________________________
2️⃣  Running Monthly Sales Totals
Window Function: SUM() OVER()
Calculate cumulative sales totals by month and region to monitor revenue growth over time.
________________________________________
3️⃣  Month-over-Month Sales Growth
Window Function: LAG() (or LEAD())
Measure month-to-month changes in sales revenue to assess whether performance is improving or declining.
________________________________________
4️⃣   Customer Segmentation into Quartiles
Window Function: NTILE(4)
Divide customers into four segments based on total spending, enabling focused marketing efforts.
________________________________________
5️⃣  Moving Average Sales Analysis
Window Function: AVG() OVER()
Compute a three-month moving average of sales revenue to smooth out short-term fluctuations and reveal long-term trends.
________________________________________
PART A — SQL JOINs: Business Interpretation
1️⃣  INNER JOIN — Valid Transactions
This query returns sales records linked to existing customers and products, ensuring analysis is based on complete and valid transaction data. It supports accurate revenue reporting and performance evaluation.
2️⃣  LEFT JOIN — Customers with No Sales
Identifies customers who are registered but have not made any purchases. These inactive or potential new clients may benefit from targeted marketing and engagement initiatives, aiding retention efforts.
3️⃣  RIGHT JOIN — Products with No Sales
Highlights products without any sales activity, indicating potential low demand or ineffective placement. This insight helps management reconsider inventory or adjust product strategies.
4️⃣  FULL OUTER JOIN — Comprehensive Overview
Combines all matched and unmatched customer, product, and sales records to provide a complete picture. This helps identify inactive customers and unsold products, supporting well-informed business decisions.
5️⃣ SELF JOIN — Customers in the Same Region
Compares customers within the same geographic area to analyze distribution and potential competition, guiding region-specific marketing and sales plans.
________________________________________
PART B — WINDOW FUNCTIONS
1️⃣  Ranking Function (RANK)
Ranks products by total revenue to pinpoint top performers, helping management prioritize inventory and promotional efforts.
2️⃣  Aggregate Window Function (Running Total)
Tracks cumulative sales over time, offering insight into business growth trends and performance progression.
3️⃣  Navigation Function (LAG)
Compares sales figures with prior periods to reveal short-term increases or decreases, aiding performance evaluation.
4️⃣  Distribution Function (NTILE)
Segments customers into spending groups, highlighting high-value and low-value segments for tailored marketing strategies.
________________________________________
STEP 7 — RESULTS ANALYSIS
1️⃣  Descriptive Analysis — What happened?
The analysis reveals overall sales performance across customers, products, and time frames. Some products and customers generate significant revenue, while others show inactivity. Sales trends highlight fluctuations in performance.
2️⃣  Diagnostic Analysis — Why did it happen?
Differences in performance are driven by variations in customer purchasing behavior and product demand. Certain regions and products perform better due to higher engagement, while inactive customers and unsold products reflect low interest or demand.
3️⃣  Prescriptive Analysis — What should be done next?
Management should focus on retaining valuable customers and boosting engagement with inactive ones. Underperforming products should be reviewed for improvement or possible discontinuation. Implementing targeted marketing and optimizing inventory will help enhance overall performance.

“All sources were properly cited. Implementations and analysis represent original work. No AI￾generated content was copied without attribution or adaptation.”
