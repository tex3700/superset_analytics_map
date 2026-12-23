# ADB Table: metrika_goal_daily

---
type: adb_table
name: metrika_goal_daily
schema: adb
database: ADB
updated_by:
  - n8n:rawmid_metrika_goals_daily
source_tables:
  - yandex_metrika:19444381
used_by_datasets:
  - metrika_goal_daily_v1
---

Факт достижений целей счётчика `19444381`. Первичный ключ — `(counter_id, report_date, goal_id)`. `report_date` — календарный день Метрики, Москва. `reaches` приходит из метрики `ym:s:goal<ID>reaches`. `loaded_at_utc` показывает время записи факта. [Процесс обновления](../ingestion/rawmid-metrika-goals-daily.md)

## Справочник и журнал

- `adb.metrika_goal_dictionary` хранит названия целей и `first_active_date` по ключу `(counter_id, goal_id)`. Дата создания всех шести целей подтверждена в истории Метрики — `2026-12-01`.
- `adb.marketing_analytics_load_run` хранит диапазон, время в UTC, статус ответа и число строк записи. Для этого потока используются `source_system = 'yandex_metrika'`, `source_key = '19444381'` и `report_type = 'goals_daily'`.

За 11 декабря шесть нулевых значений получены отдельным запросом с метрикой визитов и записаны как `run_id=6`. История за 1–20 декабря содержит 120 фактов за 20 дней.
