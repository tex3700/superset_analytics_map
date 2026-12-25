# ADB Table: advisor_v3_daily

---
type: adb_table
name: advisor_v3_daily
schema: adb
grain: день UTC и советник V3
updated_by:
  - adb_cron_php:move_advisor_v3_daily
used_by_datasets:
  - advisor_v3_daily
---

Первичный ключ `(report_date_utc, advisor_id)`. Источник — `madeindream.oc_ai_advisor_v3_turn`. Учитываются ходы с `state = 'committed'` и непустым `final_message_id`. День определяется по `finished_at` в UTC.

| Поле | Содержание |
|---|---|
| `report_date_utc` | Завершившийся день UTC |
| `advisor_id` | Код советника V3 |
| `committed_turns` | Число подходящих ходов |
| `distinct_dialogs` | Число уникальных `(customer_id, advisor_id, thread_id)` внутри дня |
| `loaded_at_utc` | Время записи агрегата в ADB |

Дедупликация выполняется в MID. В ADB сохраняются дата, код советника, два агрегата и время записи. Дни без подходящих ходов пропускаются. Служебная таблица `adb.advisor_v3_daily_load_state` хранит строку `load_id = 1` с датой покрытия `data_through_utc`, началом последнего окна и временем успешной загрузки.

Первая загрузка записана 24 декабря 2026 года в 23:38:58 UTC. Служебная дата покрытия — 23 декабря. Доступная история на этот момент содержала 50 строк по датам и советникам и 566 завершённых ходов, первая дата активности — 27 июля 2026 года. За 21–23 декабря все 12 строк по четырём советникам совпали с MID по обеим метрикам. Контроль качества не вернул строк с нулевыми или противоречивыми значениями. [Порядок загрузки CRM](../ingestion/adb-cron-php.md#загрузка-метрик-советников-v3) · [Датасет № 61](../datasets/advisor_v3_daily.md)
