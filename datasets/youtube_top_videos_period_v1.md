# Dataset: youtube_top_videos_period_v1

---
type: dataset
name: youtube_top_videos_period_v1
superset_dataset_id: 59
superset_type: virtual
database: ADB
database_id: 4
schema: adb
depends_on:
  - adb.youtube_analytics_fact
  - adb.youtube_video_dictionary
used_by_charts:
  - youtube-top-videos-period
---

Одна строка соответствует ролику `video_id` за последний сохранённый период топа. Показываются просмотры, минуты просмотра и позиция `rank_in_period` из ответа, отсортированного по просмотрам. Обе границы периода включены и используют календарь `America/Los_Angeles`. Метаданные соединяются по `video_id`. При отсутствии свежего названия показывается идентификатор ролика. `published_at_utc` — момент публикации в UTC.

[Факт в ADB](../tables/youtube_analytics_fact.md) · [Чарт № 155](../charts/youtube-top-videos-period.md)

## SQL

```sql
WITH latest_period AS (
    SELECT period_start, period_end
    FROM adb.youtube_analytics_fact
    WHERE channel_id = 'UCvXXHCfiKRFooyrLKb1-U4w'
      AND report_type = 'top_video_period'
    GROUP BY period_start, period_end
    ORDER BY period_end DESC, (DATEDIFF(period_end, period_start) = 13) DESC, period_start
    LIMIT 1
)
SELECT
    f.period_start,
    f.period_end,
    CONCAT(f.period_start, ' — ', f.period_end) AS report_period,
    f.dimension_value AS video_id,
    COALESCE(d.video_title, f.dimension_value) AS video_title,
    d.published_at_utc,
    f.rank_in_period,
    f.views,
    f.estimated_minutes_watched,
    f.loaded_at_utc
FROM adb.youtube_analytics_fact AS f
JOIN latest_period AS p ON p.period_start = f.period_start AND p.period_end = f.period_end
LEFT JOIN adb.youtube_video_dictionary AS d
    ON d.video_id = f.dimension_value
   AND d.loaded_at_utc >= UTC_TIMESTAMP() - INTERVAL 30 DAY
WHERE f.channel_id = 'UCvXXHCfiKRFooyrLKb1-U4w'
  AND f.report_type = 'top_video_period'
```
