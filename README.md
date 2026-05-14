# Sales-and-Customer-analytics-dashboard
-- Step 1 : Append all monthly sales tables together

CREATE OR REPLACE TABLE `rfmanalysis-3011.sales.sales2025` AS

SELECT * FROM `rfmanalysis-3011.sales.sales202501`
UNION ALL
SELECT * FROM `rfmanalysis-3011.sales.sales202502`
UNION ALL
SELECT * FROM `rfmanalysis-3011.sales.sales202503`
UNION ALL
SELECT * FROM `rfmanalysis-3011.sales.sales202504`
UNION ALL
SELECT * FROM `rfmanalysis-3011.sales.sales202505`
UNION ALL
SELECT * FROM `rfmanalysis-3011.sales.sales202506`
UNION ALL
SELECT * FROM `rfmanalysis-3011.sales.sales202507`
UNION ALL
SELECT * FROM `rfmanalysis-3011.sales.sales202508`
UNION ALL
SELECT * FROM `rfmanalysis-3011.sales.sales202509`
UNION ALL
SELECT * FROM `rfmanalysis-3011.sales.sales202510`
UNION ALL
SELECT * FROM `rfmanalysis-3011.sales.sales202511`;

--Step 2: calculate recency, frequency, monetary, r,f,m ranks
-- Combine views with CTEs
CREATE OR REPLACE VIEW `rfmanalysis-3011.sales.rfm_metrics` AS

WITH current_date AS (
    SELECT DATE('2026-03-06') AS analysis_date
),

rfm AS (
    SELECT
        CustomerID,
        MAX(OrderDate) AS last_order_date,

        DATE_DIFF(
            (SELECT analysis_date FROM current_date),
            MAX(OrderDate),
            DAY
        ) AS recency,

        COUNT(*) AS frequency,

        SUM(OrderValue) AS monetary

    FROM `rfmanalysis-3011.sales.sales_2025`

    GROUP BY CustomerID
)

SELECT
    *,

    ROW_NUMBER() OVER (ORDER BY recency ASC) AS r_rank,

    ROW_NUMBER() OVER (ORDER BY frequency DESC) AS f_rank,

    ROW_NUMBER() OVER (ORDER BY monetary DESC) AS m_rank
    FROM rfm;
    --Step 3 : Assing decline (10=Best, 1=Worst)
CREATE OR REPLACE VIEW `rfmanalysis-3011.sales.rfm_scores`
AS
SELECT
*,
 NTILE(10)OVER(ORDER BY r_rank DESC) AS r_score,
  NTILE(10)OVER(ORDER BY f_rank DESC) AS f_score,
   NTILE(10)OVER(ORDER BY m_rank DESC) AS m_score,
FROM `rfmanalysis-3011.sales.rfm_metrics`;


--Step 4 : total score
CREATE OR REPLACE VIEW `rfmanalysis-3011.sales.rfm_total_scores`
AS
SELECT 
 CustomerID,
 recency,
 frequency,
 monetary,
 r_score,
 f_score,
 m_score,
 (r_score + f_score + m_score) AS rfm_total_score
FROM `rfmanalysis-3011.sales.rfm_scores`
order by rfm_total_score desc;

-- Step 5 BI ready rfm segments table
create or replace table `rfmanalysis-3011.sales.rfm_segments_final`
as 
select
 CustomerID,
 recency,
 frequency,
 monetary,
 r_score,
 f_score,
 m_score,
 rfm_total_score,
 case
 when rfm_total_score >=28 THEN 'Champions' --28-30
when rfm_total_score >=24 THEN 'Loyal VIPs'
when rfm_total_score >=20 THEN 'Potential Loyalist'
when rfm_total_score >=16 THEN 'Promising'
when rfm_total_score >=12 THEN 'Engaged'
when rfm_total_score >=8 THEN 'Requires Attention'
when rfm_total_score >=4 THEN 'At Risk'
else 'Lost/Inactive'
end as rfm_segment
from `rfmanalysis-3011.sales.rfm_total_scores`
ORDER BY rfm_total_score DESC;




FROM rfm;




<img width="1366" height="768" alt="powerbi " src="https://github.com/user-attachments/assets/2dc154ee-7ab8-45eb-9d60-709c91ed691a" />
