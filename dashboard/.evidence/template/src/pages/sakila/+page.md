# Exploring Sakila Database - Lab 1

### Våra 5 största kunder

<DataTable data={df_big_spenders}> 
  <Column id="full_name" title="Kundens Namn" />
  <Column id="total_spent" title="Totalt Spenderat ($)" />
</DataTable>

```sql df_big_spenders
SELECT
c.first_name || ' ' || c.last_name as full_name,
SUM(p.amount) as total_spent
FROM
sakila.customer c
LEFT JOIN sakila.payment p USING (customer_id)
GROUP BY
full_name
ORDER BY
total_spent DESC
LIMIT
5;
```
