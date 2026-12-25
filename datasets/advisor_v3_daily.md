# Dataset: advisor_v3_daily

---
type: dataset
name: advisor_v3_daily
superset_dataset_id: 61
superset_type: physical
database: ADB
database_id: 4
schema: adb
physical_table: adb.advisor_v3_daily
depends_on:
  - adb.advisor_v3_daily
used_by_charts:
  - advisor-v3-committed-turns
  - advisor-v3-distinct-dialogs-daily
---

Одна строка соответствует завершившемуся дню UTC и советнику V3. Временная колонка — `report_date_utc`, разбивка — `advisor_id`. [Таблица ADB и правила расчёта](../tables/advisor_v3_daily.md)

| Показатель | SQL |
|---|---|
| Завершённые ходы V3 | `SUM(committed_turns)` |
| Уникальные диалоги V3 за день | `SUM(distinct_dialogs)` |

Число ходов суммируется по дням. Число уникальных диалогов показывается с шагом **Day**. Для уникальных диалогов за несколько дней требуется отдельный расчёт `DISTINCT` в MID на всём интервале.

Датасет подключён к чартам № 167 и № 168 на [дашборде № 19](../dashboards/rawmid-app-club-advisors-feed.md). В ADB подтверждена история с 27 июля по 23 декабря 2026 года UTC по состоянию на первую загрузку, а на чартах проверен фильтр **«Период (UTC)»**.
