# Dataset: order_channel_daily_v1

---
type: dataset
name: order_channel_daily_v1
superset_dataset_id: 44
superset_type: virtual
database: ADB
schema: adb
depends_on:
  - adb.orders
  - adb.order_payment_net_v1
used_by_charts: []
---

Действующий виртуальный датасет № 44 в Superset. Источник атрибуции — [перенос заказов из MID в ADB](../ingestion/adb-cron-php.md#атрибуция-заказов-и-регистраций-mid).

## Правила расчёта

- Число заказов — уникальные `shop_order_id` по дате `orders.date_added`. Для счётчика используются статусы продаж из [отчёта по воронке](./mart_lid_orders.md). Пустой статус, отмена, неудавшийся заказ и возврат исключаются. Поскольку используется текущий статус, итог за прошлый день может измениться.
- Подтверждённая нетто-выручка — `net_paid_amount` по `paid_date` из [order_payment_net_v1](./order_payment_net_v1.md) для оплат с подтверждённой суммой поступления и указанной валютой. Принятый возврат уменьшает сумму в день исходной оплаты. Статус заказа не влияет на включение денежного факта. Полнота финансового KPI зависит от покрытия способов оплаты в `order_payment_net_v1`.
- Для обеих метрик исключены известные кабинеты маркетплейсов по списку `mart_lid_orders`. В периметре остаются B2B, ручные заказы и заказы с `unknown`, включая заказы без привязки к аккаунту.
- Доля сайта и приложения — сумма их подтверждённой нетто-выручки, делённая на нетто-выручку всех каналов в этом периметре за тот же период и в той же валюте. Отчётный период доли начинается с первого полного дня подтверждённой атрибуции. День соответствует дате, записанной в источнике факта.

## SQL датасета

```sql
WITH orders_in_scope AS (
    SELECT
        o.shop_order_id,
        o.date_added,
        TRIM(o.order_status) AS order_status,
        CASE
            WHEN o.sales_channel IN ('site', 'app', 'b2b', 'admin') THEN o.sales_channel
            ELSE 'unknown'
        END AS sales_channel,
        CASE WHEN o.sales_channel = 'app' THEN o.app_platform END AS app_platform,
        CASE WHEN o.sales_channel = 'app' THEN o.distribution_channel END AS distribution_channel
    FROM adb.orders AS o
    WHERE COALESCE(o.shop_customer_id, 0) NOT IN (
        59522, 50043, 17536, 90224, 107545, 76752, 84811,
        88147, 111661, 95888, 26278, 77219, 106532
    )
)
SELECT
    DATE(o.date_added) AS metric_date,
    'order' AS fact_type,
    o.sales_channel,
    o.app_platform,
    o.distribution_channel,
    CAST(NULL AS CHAR(3)) AS currency,
    COUNT(DISTINCT o.shop_order_id) AS orders_count,
    CAST(NULL AS DECIMAL(18, 2)) AS net_paid_amount
FROM orders_in_scope AS o
WHERE o.date_added IS NOT NULL
  AND o.order_status <> ''
  AND o.order_status NOT IN (
      'Отменен', 'Отмена (дублирующийся заказ)', 'Неудавшийся', 'Возврат',
      CONCAT('Возврат б', CHAR(92), 'у'), 'Возврат средств'
  )
GROUP BY DATE(o.date_added), o.sales_channel, o.app_platform, o.distribution_channel

UNION ALL

SELECT
    p.paid_date AS metric_date,
    'payment' AS fact_type,
    o.sales_channel,
    o.app_platform,
    o.distribution_channel,
    p.currency,
    0 AS orders_count,
    SUM(p.net_paid_amount) AS net_paid_amount
FROM adb.order_payment_net_v1 AS p
JOIN orders_in_scope AS o ON o.shop_order_id = p.order_id
WHERE p.paid_date IS NOT NULL
  AND p.verified_gross_received_amount IS NOT NULL
  AND NULLIF(TRIM(p.currency), '') IS NOT NULL
GROUP BY p.paid_date, o.sales_channel, o.app_platform, o.distribution_channel, p.currency
```

## Уровень детализации и метрики

Строка соответствует сочетанию дня, типа факта, канала, платформы, дистрибуции и валюты. У строк `order` валюта пуста. Заказы и оплаты агрегируются независимо, поэтому несколько платежей не увеличивают счётчик заказов. Оплаты без связанного заказа MID проверяются при приёмке отдельно.

| Имя метрики в Superset | SQL expression | Фильтр чарта |
|---|---|---|
| `orders_count` | `SUM(orders_count)` | `fact_type = order` |
| `verified_net_revenue` | `SUM(net_paid_amount)` | `fact_type = payment`, одна валюта |
| `site_app_revenue_share` | `1.0 * SUM(CASE WHEN sales_channel IN ('site', 'app') THEN net_paid_amount ELSE 0 END) / NULLIF(SUM(net_paid_amount), 0)` | `fact_type = payment`, одна валюта, все каналы |

Доля рассчитывается заново для каждого диапазона или временного интервала. Знаменатель предполагает полный периметр каналов, платформ и способов дистрибуции. При нулевом знаменателе доля пуста.
