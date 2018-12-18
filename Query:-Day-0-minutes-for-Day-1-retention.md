Suggested metric in this post:
[Why the first ten minutes are crucial if you want to keep players coming back](https://medium.com/googleplaydev/why-the-first-ten-minutes-is-crucial-if-you-want-to-keep-players-coming-back-to-your-mobile-game-4a89031b6308)

Query:
```sql
SELECT total_engagement_time_min_day0 day0_total_engagement_time_min, 
       SUM(case when total_engagement_time_min_day1 is null then 0 else 1 end)/COUNT(*) day1_retention, 
       COUNT(*) day0_users,
       SUM(count_level_start) day0_count_level_start, 
       SUM(count_games_completed) day0_count_games_completed, 
       SUM(count_games_won) day0_count_games_won
FROM
(
  SELECT 
        tbl_user_engagement_per_day0.uid,
        tbl_user_engagement_per_day0.total_engagement_time_min total_engagement_time_min_day0,
        tbl_user_engagement_per_day1.total_engagement_time_min total_engagement_time_min_day1,
        count_games_completed,
        count_games_won,
        count_level_start
  FROM
  (
    SELECT uid, 
           cast((timestamp_micros - first_open_timestamp_micros)/(1000000 * 60 * 60 * 24) as Int64) user_age_in_days, 
           cast(SUM(engagement_time_msec)/(1000 * 60) as Int64) total_engagement_time_min, 
           SUM(count_games_completed) count_games_completed, 
           SUM(count_games_won) count_games_won, 
           SUM(count_level_start) count_level_start
    FROM
      (
      SELECT 
          user_pseudo_id as uid, 
          event_timestamp timestamp_micros,
          user_first_touch_timestamp first_open_timestamp_micros, 
          event_name, 
          app_info.version,   
          max(case when event_dim_params.key = 'engagement_time_msec' then event_dim_params.value.int_value end) engagement_time_msec,
          SUM(case when event_name = 'level_start' AND event_dim_params.key = 'level' then 1 end) count_level_start,
          SUM(case when event_dim_params.key = 'game_won' then 1 else 0 end) count_games_completed,
          SUM(case when event_dim_params.key = 'game_won' then event_dim_params.value.int_value end) count_games_won
          FROM `analytics_XXXX.events_201812*`,
          UNNEST(event_params) as event_dim_params
        GROUP BY 
            user_pseudo_id, 
            event_timestamp, 
            user_first_touch_timestamp, 
            event_name, 
            app_info.version
      )
    GROUP BY uid, user_age_in_days
    HAVING user_age_in_days = 0
  ) tbl_user_engagement_per_day0
   LEFT JOIN
  (
    SELECT 
         uid, 
         cast((timestamp_micros - first_open_timestamp_micros)/(1000000 * 60 * 60 * 24) as Int64) user_age_in_days,
         cast(SUM(engagement_time_msec)/(1000 * 60) as Int64) total_engagement_time_min
    FROM
      (
      SELECT 
           user_pseudo_id as uid, 
           event_timestamp as timestamp_micros,
           user_first_touch_timestamp first_open_timestamp_micros, 
           event_name,
           app_info.version,
           max(case when event_dim_params.key = 'engagement_time_msec' then event_dim_params.value.int_value end) engagement_time_msec
      FROM `analytics_XXXX.events_201812*`,
          UNNEST(event_params) as event_dim_params
      GROUP BY 
          user_pseudo_id, 
          event_timestamp, 
          user_first_touch_timestamp, 
          event_name, 
          app_info.version
      )
    GROUP BY uid, user_age_in_days
    HAVING user_age_in_days = 1
  ) tbl_user_engagement_per_day1
    ON tbl_user_engagement_per_day0.uid = tbl_user_engagement_per_day1.uid
)
GROUP BY total_engagement_time_min_day0
ORDER BY total_engagement_time_min_day0
```