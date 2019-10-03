```sql
SELECT geo.country, event_date, COUNT(*) users
FROM `analytics_XXXXXXXXXXX.events_*`
WHERE _TABLE_SUFFIX BETWEEN '20190920' AND '20191003' 
AND event_name = 'first_open'
/*AND geo.country = "United States"*/
GROUP BY geo.country, event_date
ORDER BY geo.country, event_date DESC