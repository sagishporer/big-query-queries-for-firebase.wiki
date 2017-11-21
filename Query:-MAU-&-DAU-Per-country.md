MAU per country (for specific month)

```sql
SELECT user_dim.geo_info.country, COUNT(distinct user_dim.app_info.app_instance_id) users
FROM `[AppTable].app_events_201710*`
GROUP BY user_dim.geo_info.country
ORDER BY users DESC
```

DAU per country (for specific day)

```sql
SELECT user_dim.geo_info.country, COUNT(distinct user_dim.app_info.app_instance_id) users
FROM `[AppTable].ANDROID.app_events_20171011`
GROUP BY user_dim.geo_info.country
ORDER BY users DESC
```

