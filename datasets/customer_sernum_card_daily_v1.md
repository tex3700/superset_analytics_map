# Dataset: customer_sernum_card_daily_v1

---
type: dataset
name: customer_sernum_card_daily_v1
superset_dataset_id: 54
superset_type: virtual
database: ADB
database_id: 4
schema: adb
depends_on:
  - adb.customer_sernum_daily
used_by_charts:
  - marketing-registered-device-cards
  - marketing-registered-device-cards-daily
---

Показывает дневной снимок карточек техники, созданных покупателями в MID. В ADB уже агрегированы `customer_sernum.date_added` и нормализованный источник при `who_add = 'ЛК'`. Одна строка — день Москвы и `source_label`. Пустой источник отображается как «Не определено». [Источник ADB](../tables/customer_sernum_daily.md)

Метрика — `SUM(cards_count)`. За 17 декабря в снимке десять карточек сайта и одна приложения. Для отдельных событий регистрации используется [датасет № 55](device_registration_event_daily_v1.md).

На [дашборде № 17](../dashboards/rawmid-zakazy-registratsii-i-tseli-prilozheniya.md) размещены таблица № 140 и дневной график № 146.

## SQL

```sql
SELECT
    report_date,
    COALESCE(NULLIF(registration_source, ''), 'Не определено') AS source_label,
    cards_count
FROM adb.customer_sernum_daily
```
