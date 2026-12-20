# See why a query is slow

```sql
EXPLAIN ANALYZE
SELECT * FROM orders WHERE customer_id = 42 ORDER BY created_at DESC LIMIT 20;
```

Runs the query and shows the real plan with timings (PostgreSQL, and MySQL 8.0.18+). A `Seq Scan` on a big table usually means a missing index, here on `(customer_id, created_at)`.
