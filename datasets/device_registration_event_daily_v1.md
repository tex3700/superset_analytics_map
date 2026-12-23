# Dataset: device_registration_event_daily_v1

---
type: dataset
name: device_registration_event_daily_v1
superset_dataset_id: 55
superset_type: virtual
database: ADB
database_id: 4
schema: adb
depends_on:
  - adb.device_registration_events
used_by_charts:
  - marketing-device-registration-events
  - marketing-device-registration-events-daily
---

Показывает события регистрации техники из журнала MID. В ADB они приходят с `customer_sernum_log.date_added2` в `registered_at`. Одна строка датасета — день Москвы и `source_label`. Группы включают сайт, приложение, MCP и отсутствующий источник. Гостевые события входят в счётчик. [Источник ADB](../tables/device_registration_events.md)

Метрика — `SUM(events_count)`. 17 декабря в журнале 11 событий сайта и одно приложения. Для снимка карточек используйте [датасет № 54](customer_sernum_card_daily_v1.md).

На [дашборде № 17](../dashboards/rawmid-zakazy-registratsii-i-tseli-prilozheniya.md) размещены таблица № 141 и дневной график № 150. Карточки техники показаны отдельно.

## SQL

```sql
SELECT
    DATE(registered_at) AS report_date,
    COALESCE(NULLIF(TRIM(registration_source), ''), 'Не определено') AS source_label,
    COUNT(*) AS events_count
FROM adb.device_registration_events
WHERE registered_at >= '1000-01-01'
GROUP BY DATE(registered_at), COALESCE(NULLIF(TRIM(registration_source), ''), 'Не определено')
```
