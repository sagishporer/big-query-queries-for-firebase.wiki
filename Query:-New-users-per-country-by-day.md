```sql
SELECT geo.country, event_date, COUNT(*) users
FROM `analytics_XXXXXXXXXXX.events_2019092*`
WHERE event_name = 'first_open'
/*AND geo.country = "United States"*/
GROUP BY geo.country, event_date
ORDER BY geo.country, event_date DESC