## Question:

### What percent of shootings are done by people with mental health issues?

To answer this question we will use the compound query:

```sql
SELECT
    (COUNT(CASE WHEN `prior_signs_reported` = 'yes' THEN 1 END) / COUNT(*)) * 100 AS percentage
FROM
    mental_health;
```

