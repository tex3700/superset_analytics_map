# Dataset: device_customer_cohorts_v1

---
type: dataset
name: device_customer_cohorts_v1
superset_dataset_id: 46
superset_type: virtual
database: ADB
schema: adb
depends_on:
  - adb.device_registration_events
  - adb.orders
used_by_charts:
  - kogorty_klientov_po_pervoy_pokupke_i_registratsii_tekhniki
---

## Назначение

Когорты клиентов по месяцу первой наблюдаемой покупки или регистрации техники. Основной маркетинговый показатель — доля клиентов, впервые оформивших подходящий заказ на сайте или в приложении RAWMID после регистрации техники с маркетплейса.

События поступают из [журнала регистрации техники](../tables/device_registration_events.md), заказы — из [adb.orders](../tables/orders.md). Источники обновляет [ежедневный ADB cron](../ingestion/adb-cron-php.md#загрузка-данных-для-когорт-регистрации-техники).

## Уровень детализации и правила расчёта

Одна строка на сочетание `cohort_type` и `customer_id`. Покупатель может входить в оба типа когорт. Клиенты без повторных заказов сохраняются с `repeat_order_count = 0`.

| Тип когорты | Событие входа |
|---|---|
| `overall` | Более раннее из первого подходящего заказа MID и первой регистрации техники. При совпадении времени выбирается заказ. |
| `marketplace_registration` | Первая наблюдаемая регистрация техники с покупкой на Ozon, WB, Яндекс Маркете или Kaspi. При совпадении времени выбирается событие с меньшим ID. |

- `cohort_at` — точное время входа, `cohort_month` — первый день его календарного месяца. `anchor_kind`, `anchor_order_id` и `registration_event_id` позволяют проследить исходное событие.
- `registration_source` — где зарегистрировали технику. `purchase_channel` — где её купили. `purchase_channel_source` показывает основание `order`, `shipment` или `customer`. `unknown` пришёл из источника, `unattributed` обозначает отсутствие атрибуции.
- Учитываются заказы в текущих статусах `3, 18, 21, 23, 29, 45`. Повторы связываются по ID клиента, идут строго после входа и исключают `anchor_order_id`. Гости и известные служебные ID маркетплейсов исключены из клиентской когорты.
- `prior_direct_segment` делит когорту маркетплейсов по предыдущим покупкам. Подтверждённый заказ сайта или приложения даёт `prior_direct_order`. Подходящий заказ с неизвестным каналом или заказ с той же секундой дают `ambiguous_prior_channel`, если покупка в своём канале ранее не подтверждена. `no_observed_direct_order` означает отсутствие такого заказа в доступной истории.
- `eligible_30d` и `eligible_90d` равны `1` для клиентов `no_observed_direct_order`, у которых окно полностью прошло. `orders_observed_until` берётся как начало даты последнего наблюдаемого заказа в ADB. `converted_30d` и `converted_90d` отмечают первый подходящий заказ `site` или `app` в пределах соответствующего окна. Доля при пустом знаменателе остаётся пустой.

## Метрики Superset

| Техническое имя | Название | SQL |
|---|---|---|
| `cohort_customers` | Клиенты в когорте | `COUNT(DISTINCT customer_id)` |
| `repeat_customers` | Клиенты с повторным заказом | `SUM(has_repeat_order)` |
| `eligible_customers_30d` | Доступно для оценки за 30 дней | `SUM(eligible_30d)` |
| `converted_customers_30d` | Перешли за 30 дней | `SUM(converted_30d)` |
| `conversion_rate_30d` | Доля перехода за 30 дней | `1.0 * SUM(converted_30d) / NULLIF(SUM(eligible_30d), 0)` |
| `eligible_customers_90d` | Доступно для оценки за 90 дней | `SUM(eligible_90d)` |
| `converted_customers_90d` | Перешли за 90 дней | `SUM(converted_90d)` |
| `conversion_rate_90d` | Доля перехода за 90 дней | `1.0 * SUM(converted_90d) / NULLIF(SUM(eligible_90d), 0)` |

Для метрик на основе `SUM` выбирают один `cohort_type`, чтобы один клиент учитывался один раз в выбранной группе.

## Созданный чарт

| Чарт | ID | Настройка |
|---|---:|---|
| [Когорты клиентов по первой покупке и регистрации техники](../charts/kogorty-klientov-po-pervoy-pokupke-i-registratsii-tekhniki.md) | `132` | Таблица просмотра результата датасета без фильтров чарта |

## Рекомендуемые чарты

| Чарт | Формат и показатели | Куда добавить |
|---|---|---|
| Переход с маркетплейсов по когортам | Таблица по `cohort_month` и `purchase_channel`. Размер когорты, знаменатель, число и доля переходов за 30 и 90 дней. Фильтр `marketplace_registration`. | Новый дашборд «Когорты покупателей и повторные продажи», вкладка «Переход с маркетплейсов». |
| Клиенты и повторы по месяцу входа | Группированная столбчатая диаграмма с `cohort_customers` и `repeat_customers`. Фильтр `overall`. Показатели отражают число клиентов. У более ранних когорт больше времени на повтор. | [Детализация по продажам и воронке лидов](../dashboards/detalizatsiya-po-prodazham-i-voronke-lidov.md), ID `14`, блок «Повторные покупки». |

## Сверка

В ADB за 13 декабря 2026 года получено пять событий с известным ID клиента, все `site`. Одно Kaspi подтверждено отгрузкой, два Ozon указаны клиентами, два RAWMID разделены между ответом клиента и отгрузкой. Число событий и число уникальных клиентов рассчитываются на разных уровнях детализации. Для этой когорты на момент сверки 30- и 90-дневные окна ещё открыты.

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
prior_order_evidence AS (
    SELECT
        c.customer_id,
        MAX(CASE WHEN o.order_at < c.cohort_at AND o.order_channel IN ('site', 'app') THEN 1 ELSE 0 END)
            AS has_prior_direct,
        MAX(CASE WHEN o.order_at IS NOT NULL AND (o.order_channel = 'unknown' OR o.order_at = c.cohort_at)
                 THEN 1 ELSE 0 END) AS has_ambiguous_prior
    FROM cohort_members AS c
    LEFT JOIN qualified_orders AS o
        ON o.customer_id = c.customer_id
       AND o.order_at <= c.cohort_at
       AND (c.anchor_order_id IS NULL OR o.shop_order_id <> c.anchor_order_id)
    WHERE c.cohort_type = 'marketplace_registration'
    GROUP BY c.customer_id
),
repeat_activity AS (
    SELECT
        cohort_type,
        customer_id,
        COUNT(*) AS repeat_order_count,
        MIN(order_at) AS first_repeat_order_at,
        MIN(CASE WHEN order_channel IN ('site', 'app') THEN order_at END) AS first_direct_order_at
    FROM repeat_orders
    GROUP BY cohort_type, customer_id
),
order_observation AS (
    SELECT DATE(MAX(date_added)) AS orders_observed_until
    FROM adb.orders
    WHERE date_added < CURRENT_TIMESTAMP
),
member_activity AS (
    SELECT
        c.*,
        CASE
            WHEN c.cohort_type = 'overall' THEN NULL
            WHEN p.has_prior_direct = 1 THEN 'prior_direct_order'
            WHEN p.has_ambiguous_prior = 1 THEN 'ambiguous_prior_channel'
            ELSE 'no_observed_direct_order'
        END AS prior_direct_segment,
        coverage.orders_observed_until,
        COALESCE(a.repeat_order_count, 0) AS repeat_order_count,
        a.first_repeat_order_at,
        a.first_direct_order_at
    FROM cohort_members AS c
    LEFT JOIN prior_order_evidence AS p
        ON c.cohort_type = 'marketplace_registration' AND p.customer_id = c.customer_id
    LEFT JOIN repeat_activity AS a
        ON a.cohort_type = c.cohort_type AND a.customer_id = c.customer_id
    CROSS JOIN order_observation AS coverage
),
eligible_members AS (
    SELECT
        a.*,
        CASE WHEN a.prior_direct_segment = 'no_observed_direct_order'
                  AND DATE_ADD(a.cohort_at, INTERVAL 30 DAY) <= a.orders_observed_until
             THEN 1 ELSE 0 END AS eligible_30d,
        CASE WHEN a.prior_direct_segment = 'no_observed_direct_order'
                  AND DATE_ADD(a.cohort_at, INTERVAL 90 DAY) <= a.orders_observed_until
             THEN 1 ELSE 0 END AS eligible_90d
    FROM member_activity AS a
)
SELECT
    e.cohort_type,
    e.customer_id,
    e.cohort_at,
    e.anchor_kind,
    e.anchor_order_id,
    e.registration_event_id,
    e.registration_source,
    e.purchase_channel,
    e.purchase_channel_source,
    e.anchor_marketplace,
    e.cohort_month,
    e.prior_direct_segment,
    e.orders_observed_until,
    e.repeat_order_count,
    e.first_repeat_order_at,
    e.first_direct_order_at,
    e.eligible_30d,
    e.eligible_90d,
    CASE WHEN e.repeat_order_count > 0 THEN 1 ELSE 0 END AS has_repeat_order,
    CASE WHEN e.eligible_30d = 1 AND e.first_direct_order_at < DATE_ADD(e.cohort_at, INTERVAL 30 DAY)
         THEN 1 ELSE 0 END AS converted_30d,
    CASE WHEN e.eligible_90d = 1 AND e.first_direct_order_at < DATE_ADD(e.cohort_at, INTERVAL 90 DAY)
         THEN 1 ELSE 0 END AS converted_90d
FROM eligible_members AS e
```
