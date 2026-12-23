# ADB Table: customer_sernum_daily

---
type: adb_table
name: customer_sernum_daily
schema: adb
database: ADB
updated_by:
  - php_cron:adb_cron_php
source_tables:
  - madeindream.customer_sernum
used_by_datasets:
  - customer_sernum_card_daily_v1
---

Таблица хранит число карточек техники из MID `customer_sernum` при `who_add = 'ЛК'`. [CRM cron](../ingestion/adb-cron-php.md#загрузка-карточек-техники) читает агрегат и заменяет снимок одной транзакцией. Календарная дата берётся из `date_added` по времени MID, Москва. Снимок отражает состояние карточек на момент прогона.

| Поле | Значение |
|---|---|
| `report_date` | День из `customer_sernum.date_added` |
| `registration_source` | Нормализованный код источника. Пустая строка обозначает отсутствующее значение. |
| `cards_count` | Число карточек на день и источник |
| `loaded_at_utc` | Время записи снимка в UTC |

Первичный ключ — `(report_date, registration_source)`. В снимке от `2026-12-21 23:38:58 UTC` было 1 874 агрегатные строки с последней датой `2026-12-21`. За 17 декабря подтверждены десять карточек сайта и одна приложения. События регистрации техники ведутся отдельно. [Журнал событий](device_registration_events.md)
