# Dataset: youtube_traffic_daily_v1

---
type: dataset
name: youtube_traffic_daily_v1
superset_dataset_id: 57
superset_type: virtual
database: ADB
database_id: 4
schema: adb
depends_on:
  - adb.youtube_analytics_fact
used_by_charts:
  - youtube-traffic-daily
---

Одна строка соответствует календарному дню YouTube `report_date` и коду источника `traffic_source` из `insightTrafficSourceType`. Дни считаются по `America/Los_Angeles`. В контрольную неделю просмотры по источникам совпали с общим отчётом по каждому дню. Минуты по источникам составили 30 797, а в отчёте канала — 30 835.

Сохранённые метрики — `views_total = SUM(views)` и `watch_minutes_total = SUM(estimated_minutes_watched)`. Временная колонка — `report_date`. На панели применяется фильтр «Период YouTube (PT)».

[Факт в ADB](../tables/youtube_analytics_fact.md) · [Чарт № 153](../charts/youtube-traffic-daily.md)

## SQL

```sql
SELECT
    period_start AS report_date,
    dimension_value AS traffic_source,
    views,
    estimated_minutes_watched,
    loaded_at_utc
FROM adb.youtube_analytics_fact
WHERE channel_id = 'UCvXXHCfiKRFooyrLKb1-U4w'
  AND report_type = 'traffic_daily'
```
