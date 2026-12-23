# Dataset: customer_registration_daily_v1

---
type: dataset
name: customer_registration_daily_v1
superset_dataset_id: 45
superset_type: virtual
database: ADB
schema: adb
depends_on:
  - adb.customers
used_by_charts:
  - marketing-completed-registrations-daily
---

Действующий виртуальный датасет № 45 в Superset. Источник атрибуции — [перенос клиентов из MID в ADB](../ingestion/adb-cron-php.md#атрибуция-заказов-и-регистраций-mid). Завершённые регистрации показаны в [чарте № 149](../charts/marketing-completed-registrations-daily.md) на [дашборде № 17](../dashboards/rawmid-zakazy-registratsii-i-tseli-prilozheniya.md).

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

Строка соответствует дню завершения регистрации, источнику, методу и платформе. В редакторе датасета на вкладке **Metrics** сохранена метрика `registrations_count` с выражением `SUM(registrations_count)`. Superset использует её во внешнем `SELECT`, чтобы сложить группы методов и платформ в дневные итоги по источнику. После исправления выражения запрос чарта снова выполняется.
