**Definitions:**
* **D0** - Day of `first_open` event
* **Retention** - No `remove_app` event for the user


```sql
SELECT
    event_date,
    SUM(CASE WHEN event1 IS NULL THEN sequence_count ELSE 0 END) as first_open_without_remove,
    SUM(sequence_count) as sum_first_open,
    SUM(CASE WHEN event1 IS NULL THEN sequence_count ELSE 0 END)/SUM(sequence_count) as retention_rate_on_first_day  
FROM
(
  SELECT event_date, event0, event1, count(*) as sequence_count
  FROM
    (
    SELECT 
      event_date,
      LEAD(event_name, 0) OVER (PARTITION BY event_date, user_pseudo_id ORDER BY event_timestamp) as event0,
      LEAD(event_name, 1) OVER (PARTITION BY event_date, user_pseudo_id ORDER BY event_timestamp) as event1
    FROM `analytics_XXXXXXXX.events_*`
    WHERE _TABLE_SUFFIX BETWEEN '20200920' AND '20201120' 
    AND event_name in ('first_open','app_remove')
    )
  WHERE event0 = 'first_open'
  AND ((event1 = 'app_remove')OR(event1 IS NULL))
  GROUP BY event_date, event0, event1
)
GROUP BY event_date
ORDER BY event_date
```