Build events time line. Current query filters the time line to display only sequences that starts with "first_open".

Query:
```sql
SELECT 
  SUM(user_first_open) as first_open_events_count, 
  SUM(user_uninstall) as uninstall_events_count, 
  SUM(tutorial_begin) as tutorial_begin_count,
  SUM(tutorial_complete) as tutorial_complete_count,
  COUNT(*) as sequence_count,
  event0, event1, event2, event3, event4, event5, event6, event7, event8, event9, 
  event10, event11, event12, event13, event14, event15, event16, event17, event18, event19
FROM 
  (
  SELECT 
    event_timestamp, user_pseudo_id,
    MIN(event_timestamp) OVER (PARTITION BY user_pseudo_id) as first_user_event_timestamp,
    MAX(CASE WHEN event_name = 'app_remove' THEN 1 ELSE 0 END) OVER (PARTITION BY user_pseudo_id) as user_uninstall,
    MAX(CASE WHEN event_name = 'first_open' THEN 1 ELSE 0 END) OVER (PARTITION BY user_pseudo_id) as user_first_open,
    MAX(CASE WHEN event_name = 'tutorial_begin' THEN 1 ELSE 0 END) OVER (PARTITION BY user_pseudo_id) as tutorial_begin,
    MAX(CASE WHEN event_name = 'tutorial_complete' THEN 1 ELSE 0 END) OVER (PARTITION BY user_pseudo_id) as tutorial_complete,
    event_name as event0,
    LEAD(event_name, 1) OVER (PARTITION BY user_pseudo_id ORDER BY event_timestamp) as event1,
    LEAD(event_name, 2) OVER (PARTITION BY user_pseudo_id ORDER BY event_timestamp) as event2,
    LEAD(event_name, 3) OVER (PARTITION BY user_pseudo_id ORDER BY event_timestamp) as event3,
    LEAD(event_name, 4) OVER (PARTITION BY user_pseudo_id ORDER BY event_timestamp) as event4,
    LEAD(event_name, 5) OVER (PARTITION BY user_pseudo_id ORDER BY event_timestamp) as event5,
    LEAD(event_name, 6) OVER (PARTITION BY user_pseudo_id ORDER BY event_timestamp) as event6,
    LEAD(event_name, 7) OVER (PARTITION BY user_pseudo_id ORDER BY event_timestamp) as event7,
    LEAD(event_name, 8) OVER (PARTITION BY user_pseudo_id ORDER BY event_timestamp) as event8,
    LEAD(event_name, 9) OVER (PARTITION BY user_pseudo_id ORDER BY event_timestamp) as event9,
    LEAD(event_name, 10) OVER (PARTITION BY user_pseudo_id ORDER BY event_timestamp) as event10,
    LEAD(event_name, 11) OVER (PARTITION BY user_pseudo_id ORDER BY event_timestamp) as event11,
    LEAD(event_name, 12) OVER (PARTITION BY user_pseudo_id ORDER BY event_timestamp) as event12,
    LEAD(event_name, 13) OVER (PARTITION BY user_pseudo_id ORDER BY event_timestamp) as event13,
    LEAD(event_name, 14) OVER (PARTITION BY user_pseudo_id ORDER BY event_timestamp) as event14,
    LEAD(event_name, 15) OVER (PARTITION BY user_pseudo_id ORDER BY event_timestamp) as event15,
    LEAD(event_name, 16) OVER (PARTITION BY user_pseudo_id ORDER BY event_timestamp) as event16,
    LEAD(event_name, 17) OVER (PARTITION BY user_pseudo_id ORDER BY event_timestamp) as event17,
    LEAD(event_name, 18) OVER (PARTITION BY user_pseudo_id ORDER BY event_timestamp) as event18,
    LEAD(event_name, 19) OVER (PARTITION BY user_pseudo_id ORDER BY event_timestamp) as event19
  FROM 
  (
    SELECT event_timestamp, user_pseudo_id, 
      CASE
        WHEN (event_name = 'screen_view') THEN CONCAT(event_name, ' ', screen_class)
        WHEN (event_name = 'select_content') THEN CONCAT(event_name, ' ', content_type, ' ', item_id)
        ELSE event_name
      END as event_name
    FROM 
      (
      SELECT event_timestamp, user_pseudo_id, event_name as event_name, 
        MAX(CASE WHEN (event_dim_params.key = 'firebase_screen_class') THEN event_dim_params.value.string_value ELSE '' END) as screen_class,
        MAX(CASE WHEN (event_dim_params.key = 'content_type') THEN event_dim_params.value.string_value ELSE '' END) as content_type,
        MAX(CASE WHEN (event_dim_params.key = 'item_id') THEN event_dim_params.value.string_value ELSE '' END) as item_id,
      FROM `analytics_XXXXX.events_*`,
        UNNEST(event_params) as event_dim_params   
      WHERE 
          _TABLE_SUFFIX BETWEEN '20241001' AND '20241001' 
      GROUP BY event_timestamp, user_pseudo_id, event_name
      )
    WHERE
      /* Ignore select_content event of referrer information */
      (event_name <> 'select_content' OR content_type <> 'referrer' OR item_id <> 'referrer')
    GROUP BY event_timestamp, user_pseudo_id, event_name
  )
  WHERE 
    event_name not in ('user_engagement', 'firebase_campaign', 'session_start')
  ORDER BY user_pseudo_id, event_timestamp
  )
WHERE 
  /* Start from first event per user, it's not required when filtering for 'first_open' event, but useful otherwise */
  event_timestamp = first_user_event_timestamp  
AND
  /* First playing sequence */
  event0 = 'first_open' /* AND event2 = 'tutorial_begin' */
GROUP BY 
  event0, event1, event2, event3, event4, event5, event6, event7, event8, event9, 
  event10, event11, event12, event13, event14, event15, event16, event17, event18, event19
ORDER BY sequence_count DESC
```