# Dataset: device_customer_repeat_orders_v1

---
type: dataset
name: device_customer_repeat_orders_v1
superset_dataset_id: 47
superset_type: virtual
database: ADB
schema: adb
depends_on:
  - adb.device_registration_events
  - adb.orders
  - adb.order_products
  - adb.order_payment_net_v1
used_by_charts:
  - povtornye_zakazy_klientov_po_kogortam
---

## Назначение

Детализация повторных заказов клиентов по когортам, каналам и месяцам после входа. Показывает, были ли в заказе аксессуары и запчасти, и сколько подтверждённой нетто-выручки принёс весь заказ в каждой валюте.

Правила входа в `overall` и `marketplace_registration` совпадают с [датасетом когорт](./device_customer_cohorts_v1.md). Заказы поступают из [adb.orders](../tables/orders.md), признаки позиций — из [adb.order_products](../tables/order_products.md), оплаты — из [adb.order_payment_net_v1](./order_payment_net_v1.md).

## Уровень детализации и поля

| `fact_type` | Уровень детализации | Назначение |
|---|---|---|
| `order` | `cohort_type` + `shop_order_id` | Подсчёт заказов и товаров в составе заказа |
| `revenue` | `cohort_type` + `shop_order_id` + `currency` | Суммирование подтверждённой нетто-выручки по валютам |

- `order_at` — дата оформления заказа. `cohort_month` — месяц входа, `month_number = 0` — заказ оформлен в том же календарном месяце, `1` — в следующем. Календарные месяцы используются для матрицы повторов, а 30- и 90-дневные окна — для долей перехода в датасете когорт.
- `order_channel` берётся из `sales_channel` для заказов в своих каналах. Заполненное поле внешней площадки имеет приоритет. Исходные `sales_channel`, `marketplace` и `order_status_id` доступны для сверки.
- `has_accessory` и `has_spare_part` агрегируются до уровня заказа. `1` означает хотя бы одну подходящую позицию, `0` — позиции классифицированы и подходящих нет, `NULL` — данных для вывода недостаточно. У одного заказа могут быть оба признака.
- `net_revenue` — сумма `net_paid_amount` из подтверждённых оплат по заказу и валюте. Оплаты агрегируются отдельно от товарных позиций. Выручка относится к месяцу оформления заказа и пересчитывается при поступлении принятых возвратов. Показатель при фильтре по аксессуарам или запчастям относится к заказу в целом. Покрытие оплат для публикации финансового KPI сверяется с независимым отчётом.

## Метрики Superset

| Техническое имя | Название | SQL |
|---|---|---|
| `repeat_orders` | Повторные заказы | `COUNT(DISTINCT CASE WHEN fact_type = 'order' THEN shop_order_id END)` |
| `accessory_orders` | Заказы с аксессуарами | `COUNT(DISTINCT CASE WHEN fact_type = 'order' AND has_accessory = 1 THEN shop_order_id END)` |
| `spare_part_orders` | Заказы с запчастями | `COUNT(DISTINCT CASE WHEN fact_type = 'order' AND has_spare_part = 1 THEN shop_order_id END)` |
| `orders_with_verified_revenue` | Заказы с подтверждённой выручкой | `COUNT(DISTINCT CASE WHEN fact_type = 'revenue' THEN shop_order_id END)` |
| `verified_net_revenue` | Подтверждённая нетто-выручка | `SUM(CASE WHEN fact_type = 'revenue' THEN net_revenue END)` |

Выручка суммируется внутри одного `cohort_type` и одной валюты. Фильтр по валюте применяется к финансовым графикам. У строк `order` валюта пустая, поэтому счётчики заказов используют собственный фильтр или оставляют валюту без фильтра.

## Созданный чарт

| Чарт | ID | Настройка |
|---|---:|---|
| [Повторные заказы клиентов по когортам](../charts/povtornye-zakazy-klientov-po-kogortam.md) | `133` | Таблица просмотра результата датасета без фильтров чарта |

## Рекомендуемые чарты

| Чарт | Формат и показатели | Куда добавить |
|---|---|---|
| Повторные заказы по месяцам после регистрации | Pivot Table. Строки `cohort_month`, столбцы `month_number`, метрика `repeat_orders`. Для покупателей с маркетплейсов — `marketplace_registration`. | Новый дашборд «Когорты покупателей и повторные продажи», вкладка «Повторные заказы». |
| Повторные заказы с аксессуарами и запчастями по каналам | Группированная столбчатая диаграмма для `overall`. Ось `order_channel`, метрики `accessory_orders` и `spare_part_orders`. Группы пересекаются, поэтому столбцы располагаются рядом. | [Детализация по продажам и воронке лидов](../dashboards/detalizatsiya-po-prodazham-i-voronke-lidov.md), ID `14`, блок «Повторные покупки». |
| Подтверждённая нетто-выручка повторных заказов | Линия по месяцу `order_at`, серии `order_channel`. Фильтры `marketplace_registration`, `fact_type = revenue` и одна валюта. | Новый дашборд «Когорты покупателей и повторные продажи», вкладка «Повторные заказы». |

## Сверка

Запросы проверки ADB вернули пустые результаты для дублей и пустых ключей по `orders.shop_order_id` и по `(order_id, payment_id)` подтверждённых оплат. Товарная сверка дала 5 534 строки с двумя `NULL` и 9 898 строк с двумя единицами. Из этого распределения видно, что статистика по двум типам позиций пересекается.

## SQL виртуального датасета

```sql
WITH order_source AS (
    SELECT
        o.shop_order_id,
        o.shop_customer_id AS customer_id,
        o.date_added AS order_at,
        o.order_status_id,
        o.order_status,
        o.sales_channel,
        o.marketplace,
        LOWER(TRIM(COALESCE(o.marketplace, ''))) AS marketplace_key
    FROM adb.orders AS o
    WHERE o.shop_customer_id > 0
      AND o.shop_customer_id NOT IN (
          59522, 50043, 17536, 90224, 107545, 76752, 84811,
          88147, 111661, 95888, 26278, 77219, 106532
      )
      AND o.order_status_id IN (3, 18, 21, 23, 29, 45)
      AND o.date_added < CURRENT_TIMESTAMP
),
qualified_orders AS (
    SELECT
        o.*,
        CASE
            WHEN o.marketplace_key IN ('-', 'unknown', 'не указано', 'не помню') THEN 'unknown'
            WHEN o.marketplace_key NOT IN ('', 'нет', 'rawmid', 'madeindream.com', 'madeindream.kz')
                THEN 'marketplace'
            WHEN o.sales_channel IN ('site', 'app', 'b2b', 'admin') THEN o.sales_channel
            ELSE 'unknown'
        END AS order_channel
    FROM order_source AS o
),
ranked_orders AS (
    SELECT
        o.*,
        ROW_NUMBER() OVER (
            PARTITION BY o.customer_id ORDER BY o.order_at, o.shop_order_id
        ) AS order_rank
    FROM qualified_orders AS o
),
ranked_registrations AS (
    SELECT
        r.*,
        ROW_NUMBER() OVER (
            PARTITION BY r.customer_id ORDER BY r.registered_at, r.customer_sernum_log_id
        ) AS registration_rank,
        ROW_NUMBER() OVER (
            PARTITION BY r.customer_id,
                CASE WHEN r.purchase_channel IN ('ozon', 'wb', 'yandex_market', 'kaspi') THEN 1 ELSE 0 END
            ORDER BY r.registered_at, r.customer_sernum_log_id
        ) AS purchase_group_rank
    FROM adb.device_registration_events AS r
    WHERE r.customer_id > 0
      AND r.customer_id NOT IN (
          59522, 50043, 17536, 90224, 107545, 76752, 84811,
          88147, 111661, 95888, 26278, 77219, 106532
      )
      AND r.registered_at < CURRENT_TIMESTAMP
),
overall_start_candidates AS (
    SELECT
        o.customer_id,
        o.order_at AS cohort_at,
        'order' AS anchor_kind,
        o.shop_order_id AS anchor_order_id,
        NULL AS registration_event_id,
        NULL AS registration_source,
        CASE
            WHEN o.order_channel IN ('site', 'app') THEN 'rawmid'
            WHEN o.order_channel = 'marketplace' THEN 'marketplace'
            ELSE 'unattributed'
        END AS purchase_channel,
        CASE WHEN o.order_channel IN ('site', 'app', 'marketplace') THEN 'order' END AS purchase_channel_source,
        o.marketplace AS anchor_marketplace
    FROM ranked_orders AS o
    WHERE o.order_rank = 1

    UNION ALL

    SELECT
        r.customer_id,
        r.registered_at,
        'device_registration',
        r.purchase_order_id,
        r.customer_sernum_log_id,
        r.registration_source,
        COALESCE(r.purchase_channel, 'unattributed'),
        r.purchase_channel_source,
        NULL
    FROM ranked_registrations AS r
    WHERE r.registration_rank = 1
),
ranked_overall_starts AS (
    SELECT
        s.*,
        ROW_NUMBER() OVER (
            PARTITION BY s.customer_id
            ORDER BY s.cohort_at, CASE WHEN s.anchor_kind = 'order' THEN 0 ELSE 1 END
        ) AS start_rank
    FROM overall_start_candidates AS s
),
cohort_starts AS (
    SELECT
        'overall' AS cohort_type,
        s.customer_id, s.cohort_at, s.anchor_kind, s.anchor_order_id,
        s.registration_event_id, s.registration_source, s.purchase_channel,
        s.purchase_channel_source, s.anchor_marketplace
    FROM ranked_overall_starts AS s
    WHERE s.start_rank = 1

    UNION ALL

    SELECT
        'marketplace_registration',
        r.customer_id, r.registered_at, 'device_registration', r.purchase_order_id,
        r.customer_sernum_log_id, r.registration_source, r.purchase_channel,
        r.purchase_channel_source, NULL
    FROM ranked_registrations AS r
    WHERE r.purchase_channel IN ('ozon', 'wb', 'yandex_market', 'kaspi')
      AND r.purchase_group_rank = 1
),
cohort_members AS (
    SELECT
        s.*,
        CAST(DATE_FORMAT(s.cohort_at, '%Y-%m-01') AS DATE) AS cohort_month
    FROM cohort_starts AS s
),
repeat_orders AS (
    SELECT
        c.*,
        o.shop_order_id,
        o.order_at,
        o.order_channel,
        o.sales_channel,
        o.marketplace,
        o.order_status_id,
        o.order_status,
        (YEAR(o.order_at) - YEAR(c.cohort_at)) * 12
            + MONTH(o.order_at) - MONTH(c.cohort_at) AS month_number
    FROM cohort_members AS c
    JOIN qualified_orders AS o
        ON o.customer_id = c.customer_id
       AND o.order_at > c.cohort_at
       AND (c.anchor_order_id IS NULL OR o.shop_order_id <> c.anchor_order_id)
),
repeat_order_ids AS (
    SELECT DISTINCT shop_order_id FROM repeat_orders
),
item_flags AS (
    SELECT
        p.shop_order_id,
        CASE
            WHEN MAX(p.is_accessory) = 1 THEN 1
            WHEN COUNT(p.is_accessory) = COUNT(*) THEN 0
        END AS has_accessory,
        CASE
            WHEN MAX(p.is_spare_part) = 1 THEN 1
            WHEN COUNT(p.is_spare_part) = COUNT(*) THEN 0
        END AS has_spare_part
    FROM adb.order_products AS p
    JOIN repeat_order_ids AS ids ON ids.shop_order_id = p.shop_order_id
    GROUP BY p.shop_order_id
),
verified_revenue AS (
    SELECT
        p.order_id,
        TRIM(p.currency) AS currency,
        SUM(p.net_paid_amount) AS net_revenue,
        COUNT(*) AS verified_payment_count
    FROM adb.order_payment_net_v1 AS p
    JOIN repeat_order_ids AS ids ON ids.shop_order_id = p.order_id
    WHERE p.source_payment_found = 1
      AND p.verified_gross_received_amount IS NOT NULL
      AND p.net_paid_amount IS NOT NULL
      AND NULLIF(TRIM(p.currency), '') IS NOT NULL
    GROUP BY p.order_id, TRIM(p.currency)
),
repeat_order_details AS (
    SELECT r.*, f.has_accessory, f.has_spare_part
    FROM repeat_orders AS r
    LEFT JOIN item_flags AS f ON f.shop_order_id = r.shop_order_id
)
SELECT
    r.*,
    'order' AS fact_type,
    CAST(NULL AS CHAR(10)) AS currency,
    CAST(NULL AS DECIMAL(38, 2)) AS net_revenue,
    CAST(NULL AS SIGNED) AS verified_payment_count
FROM repeat_order_details AS r

UNION ALL

SELECT
    r.*,
    'revenue',
    p.currency,
    p.net_revenue,
    p.verified_payment_count
FROM repeat_order_details AS r
JOIN verified_revenue AS p ON p.order_id = r.shop_order_id
```
