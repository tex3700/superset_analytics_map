# ADB Table: youtube_analytics_fact

---
type: adb_table
name: youtube_analytics_fact
schema: adb
database: ADB
updated_by:
  - n8n:rawmid_youtube_analytics_daily
source_tables:
  - youtube_analytics:UCvXXHCfiKRFooyrLKb1-U4w
used_by_datasets:
  - youtube_channel_daily_v1
  - youtube_traffic_daily_v1
  - youtube_country_period_v1
  - youtube_top_videos_period_v1
---

Ключ строки — `(channel_id, report_type, period_start, period_end, dimension_value)`. Даты отчётного периода относятся к `America/Los_Angeles`, а `loaded_at_utc` — время записи. Метрики — `views` и `estimated_minutes_watched`.

| report_type | Одна строка |
|---|---|
| `channel_daily` | День по всему каналу, обе даты равны, `dimension_value = 'all'`. |
| `traffic_daily` | День и код источника трафика. |
| `country_period` | Интервал с обеими включёнными границами и код страны. |
| `top_video_period` | Интервал и ID ролика. `rank_in_period` — его позиция в ответе топа по просмотрам. |

Дневной итог канала берётся из `channel_daily`. Данные по странам и видео описывают точные интервалы запроса. Топ ограничен 200 роликами. Сохранённые интервалы могут пересекаться. [Процесс загрузки](../ingestion/rawmid-youtube-analytics-daily.md)
