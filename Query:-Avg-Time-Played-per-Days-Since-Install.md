Suggested metric in this video: [Google Developer Day at GDC 2018 Livestream](https://www.youtube.com/watch?v=5wtlj_q3DjE?t=18135), Time: 5:02:39

Query:
```sql
SELECT 
       cast((timestamp_micros - first_open_timestamp_micros)/(1000000 * 60 * 60 * 24) as Int64) user_age_in_days, 
       (SUM(engagement_time_msec)/(1000 * 60))/COUNT(distinct uid) avg_min_per_user,
       COUNT(distinct uid) users,
       cast(SUM(engagement_time_msec)/(1000 * 60) as Int64) total_engagement_time_min
FROM
  (
  SELECT 
      user_dim.app_info.app_instance_id as uid, 
      event_dim.timestamp_micros timestamp_micros,
      user_dim.first_open_timestamp_micros first_open_timestamp_micros, event_dim.name, 
      user_dim.app_info.app_version,   
      max(case when event_dim_params.key = 'engagement_time_msec' then event_dim_params.value.int_value end) engagement_time_msec
    FROM `[AppTable].app_events_2018*`,
      UNNEST(event_dim) as event_dim,
      UNNEST(event_dim.params) as event_dim_params
    WHERE event_dim.name = "user_engagement"
    GROUP BY 
        user_dim.app_info.app_instance_id, 
        event_dim.timestamp_micros, 
        user_dim.first_open_timestamp_micros, 
        event_dim.name, 
        user_dim.app_info.app_version
  )
GROUP BY user_age_in_days
HAVING user_age_in_days >= 0 AND user_age_in_days < 100
ORDER BY user_age_in_days
```