MAU per country (for specific month)

```sql
SELECT geo.country, COUNT(distinct user_pseudo_id) users
FROM `analytics_XXXX.events_201812*`
GROUP BY geo.country
ORDER BY users DESC
```

DAU per country (for specific day)

```sql
SELECT geo.country, COUNT(distinct user_pseudo_id) users
FROM `analytics_XXXX.events_20181211`
GROUP BY geo.country
ORDER BY users DESC
```

