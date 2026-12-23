# Dataset: metrika_goal_daily_v1

---
type: dataset
name: metrika_goal_daily_v1
superset_dataset_id: 51
superset_type: virtual
database: ADB
database_id: 4
schema: adb
depends_on:
  - adb.metrika_goal_daily
  - adb.metrika_goal_dictionary
used_by_charts:
  - marketing-app-goal-reaches
  - marketing-app-goal-trends
  - marketing-app-goal-period-totals
---

Дневные достижения шести целей приложения по счётчику `19444381`. Одна строка — `counter_id`, день `report_date` по Москве и `goal_id`. Название цели берётся из справочника по паре `(counter_id, goal_id)`. [Факт ADB](../tables/metrika_goal_daily.md) и [процесс обновления](../ingestion/rawmid-metrika-goals-daily.md).

Метрика `reaches_total` с названием **Достижения цели** — `SUM(reaches)`. Серии строятся по `goal_name`. Цели могут достигаться в одном визите. Показатель описывает достижения, а установки сверяются по консолям магазинов. Отсутствующий факт оставляет разрыв ряда. За 11 декабря загружены шесть подтверждённых нулей.

На [дашборде № 17](../dashboards/rawmid-zakazy-registratsii-i-tseli-prilozheniya.md) размещены дневная таблица № 137, график динамики № 147 и таблица итогов по каждой цели за период № 151.

## SQL

```sql
SELECT
    f.counter_id,
    f.report_date,
    f.goal_id,
    d.goal_name,
    f.reaches,
    f.loaded_at_utc
FROM adb.metrika_goal_daily AS f
JOIN adb.metrika_goal_dictionary AS d
    ON d.counter_id = f.counter_id AND d.goal_id = f.goal_id
WHERE f.counter_id = 19444381
```
