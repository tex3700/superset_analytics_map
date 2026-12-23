# Dataset: youtube_channel_daily_v1

---
type: dataset
name: youtube_channel_daily_v1
superset_dataset_id: 56
superset_type: virtual
database: ADB
database_id: 4
schema: adb
depends_on:
  - adb.youtube_analytics_fact
used_by_charts:
  - youtube-channel-daily
---

Одна строка содержит итог канала `@rawmid` за отчётный день `report_date` по `America/Los_Angeles`. `views` — просмотры, `estimated_minutes_watched` — минуты просмотра. `loaded_at_utc` фиксирует время записи в ADB. Для итогов канала используется этот датасет.

Сохранённые метрики — `views_total = SUM(views)` и `watch_minutes_total = SUM(estimated_minutes_watched)`. Временная колонка — `report_date`. На панели применяется фильтр «Период YouTube (PT)».

[Факт в ADB](../tables/youtube_analytics_fact.md) · [Чарт № 152](../charts/youtube-channel-daily.md)

## SQL

```sql
SELECT
    period_start AS report_date,
    views,
    estimated_minutes_watched,
    loaded_at_utc
FROM adb.youtube_analytics_fact
WHERE channel_id = 'UCvXXHCfiKRFooyrLKb1-U4w'
  AND report_type = 'channel_daily'
```
