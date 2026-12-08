# Dataset: customer_registration_daily_v1

---
type: dataset
name: customer_registration_daily_v1
status: prepared
superset_type: virtual
database: ADB
schema: adb
depends_on:
  - adb.customers
used_by_charts: []
---

Виртуальный датасет подготовлен к созданию в Superset. Источник атрибуции — [перенос клиентов из MID в ADB](../ingestion/adb-cron-php.md#атрибуция-заказов-и-регистраций-mid).

## Правила расчёта

- Один аккаунт считается по `shop_customer_id` в день первого завершения регистрации `DATE(registered_at)`.
- Строки с пустым `registered_at` исключаются. Исторические аккаунты и незавершённые регистрации по SMS остаются вне счётчика.
- KPI регистраций приложения включает `registration_source = app` и методы `self` и `checkout`. Метод и платформа доступны для разбивки. Повторные входы и заказы используют сохранённую в MID атрибуцию аккаунта.

## SQL датасета

```sql
SELECT
    DATE(c.registered_at) AS metric_date,
    COALESCE(NULLIF(TRIM(c.registration_source), ''), 'unknown') AS registration_source,
    COALESCE(NULLIF(TRIM(c.registration_method), ''), 'unknown') AS registration_method,
    c.registration_platform,
    COUNT(DISTINCT c.shop_customer_id) AS registrations_count
FROM adb.customers AS c
WHERE c.registered_at IS NOT NULL
GROUP BY
    DATE(c.registered_at),
    COALESCE(NULLIF(TRIM(c.registration_source), ''), 'unknown'),
    COALESCE(NULLIF(TRIM(c.registration_method), ''), 'unknown'),
    c.registration_platform
```

## Уровень детализации и метрика

Строка соответствует дню завершения регистрации, источнику, методу и платформе. Метрика `registrations_count` в Superset имеет выражение `SUM(registrations_count)`.
