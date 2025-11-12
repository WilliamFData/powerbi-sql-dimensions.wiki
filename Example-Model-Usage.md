## Example in Power BI
<img width="965" height="745" alt="image" src="https://github.com/user-attachments/assets/7f72526d-402c-4f4f-b231-c13671507713" />

---
## SQL Query
SQL query combining multiple dimensions:
```sql
SELECT 
	  DD.DATE
	, FS.TRANSACTION_ID
	, PR.PRODUCT_NAME
	, SUM(FS.SALES_AMOUNT) AS SALES_AMOUNT
FROM FACT_SALES_TEST FS
	INNER JOIN DIM_DATE DD
		ON FS.DATE_DIM_ID = DD.DATE_DIM_ID
	INNER JOIN DIM_PRODUCT_TEST PR
		ON FS.PRODUCT_ID = PR.PRODUCT_ID
WHERE 1=1
GROUP BY ALL;

```