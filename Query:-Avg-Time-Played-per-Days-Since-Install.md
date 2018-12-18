Suggested metric in this video: [Google Developer Day at GDC 2018 Livestream](https://www.youtube.com/watch?v=5wtlj_q3DjE?t=18163), Time: 5:02:39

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
      user_pseudo_id as uid, 
      event_timestamp timestamp_micros,
      user_first_touch_timestamp first_open_timestamp_micros, 
      event_name, 
      app_info.version,   
      max(case when event_dim_params.key = 'engagement_time_msec' then event_dim_params.value.int_value end) engagement_time_msec
    FROM `analytics_XXXX.events_201812*`,
    UNNEST(event_params) as event_dim_params
    
    WHERE event_name = "user_engagement"
    GROUP BY 
        user_pseudo_id , 
        event_timestamp, 
        user_first_touch_timestamp , 
        event_name, 
        app_info.version
  )
GROUP BY user_age_in_days
HAVING user_age_in_days >= 0 AND user_age_in_days < 100
ORDER BY user_age_in_days
```