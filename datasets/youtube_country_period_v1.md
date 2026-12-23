# Dataset: youtube_country_period_v1

---
type: dataset
name: youtube_country_period_v1
superset_dataset_id: 58
superset_type: virtual
database: ADB
database_id: 4
schema: adb
depends_on:
  - adb.youtube_analytics_fact
used_by_charts:
  - youtube-country-period
---

Одна строка соответствует коду страны `country_code` за последний сохранённый интервал. Границы `period_start` и `period_end` включены и следуют календарю `America/Los_Angeles`. Видимая подпись периода — `report_period`. При одинаковой конечной дате SQL отдаёт предпочтение интервалу в 14 дней. Суммы по странам отражают детализацию, которую вернул API.

[Факт в ADB](../tables/youtube_analytics_fact.md) · [Чарт № 154](../charts/youtube-country-period.md)

## SQL

```sql
WITH latest_period AS (
    SELECT period_start, period_end
    FROM adb.youtube_analytics_fact
    WHERE channel_id = 'UCvXXHCfiKRFooyrLKb1-U4w'
      AND report_type = 'country_period'
    GROUP BY period_start, period_end
    ORDER BY period_end DESC, (DATEDIFF(period_end, period_start) = 13) DESC, period_start
    LIMIT 1
)
SELECT
    f.period_start,
    f.period_end,
    CONCAT(f.period_start, ' — ', f.period_end) AS report_period,
    f.dimension_value AS country_code,
    f.views,
    f.estimated_minutes_watched,
    f.loaded_at_utc
FROM adb.youtube_analytics_fact AS f
JOIN latest_period AS p ON p.period_start = f.period_start AND p.period_end = f.period_end
WHERE f.channel_id = 'UCvXXHCfiKRFooyrLKb1-U4w'
  AND f.report_type = 'country_period'
```
