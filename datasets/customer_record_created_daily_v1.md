# Dataset: customer_record_created_daily_v1

---
type: dataset
name: customer_record_created_daily_v1
superset_dataset_id: 53
superset_type: virtual
database: ADB
database_id: 4
schema: adb
depends_on:
  - adb.customers
used_by_charts:
  - marketing-created-customer-records
  - marketing-created-customer-records-daily
---

Показывает создание клиентских записей по дням Москвы и исходному признаку `adb.customers.registered`. Группа состоит из дня `DATE(date_added)` и `source_label`. `customer_records_count` — число уникальных `shop_customer_id` в группе. Значения `NULL` и пустые строки отображаются как «Не определено». [Источник ADB](../tables/customers.md)

В счёт входят записи без завершённой регистрации. Завершения по `registered_at` показаны в [отдельном датасете № 45](customer_registration_daily_v1.md). За 18 декабря проверены 27 строк `Site` и две `Mobile APP`. У 16 и одной соответственно отсутствовал `registered_at`.

На [дашборде № 17](../dashboards/rawmid-zakazy-registratsii-i-tseli-prilozheniya.md) размещены таблица № 139 и график № 145. Завершённые регистрации показаны отдельно в № 149 из датасета № 45.

## SQL

```sql
SELECT
    DATE(c.date_added) AS report_date,
    COALESCE(NULLIF(TRIM(c.registered), ''), 'Не определено') AS source_label,
    COUNT(DISTINCT c.shop_customer_id) AS customer_records_count
FROM adb.customers AS c
WHERE c.date_added >= '1000-01-01'
GROUP BY DATE(c.date_added), COALESCE(NULLIF(TRIM(c.registered), ''), 'Не определено')
```
