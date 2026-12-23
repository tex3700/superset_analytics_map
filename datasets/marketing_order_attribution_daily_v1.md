# Dataset: marketing_order_attribution_daily_v1

---
type: dataset
name: marketing_order_attribution_daily_v1
superset_dataset_id: 52
superset_type: virtual
database: ADB
database_id: 4
schema: adb
depends_on:
  - adb.orders
used_by_charts:
  - marketing-orders-by-channel
  - marketing-app-orders-daily
  - marketing-app-order-shares-and-coverage
  - marketing-app-platform-order-share
  - marketing-app-distribution-order-share
---

Датасет считает заказы по дню оформления, витрине и каналу. Для платформ приложения и каналов дистрибуции он также рассчитывает вклад в общее число заказов. Источник — [adb.orders](../tables/orders.md). Даты соответствуют московскому календарю MID.

В расчёт входят уникальные `shop_order_id`. Применяются исключения факта `order` из [датасета № 44](order_channel_daily_v1.md). Из выборки исключаются указанные служебные покупатели, пустой статус, отмены, неудавшиеся заказы и возвраты. Учитывается статус из текущего снимка заказа, поэтому прошлые даты могут измениться.

## Уровень детализации

| `fact_type` | Одна строка | Для чего использовать |
|---|---|---|
| `order_breakdown` | День, витрина, канал, платформа, дистрибуция | Число заказов, число заказов приложения и общие доли |
| `app_platform_contribution` | День, витрина, платформа приложения | Доля заказов платформы от всех заказов дня и витрины |
| `app_distribution_contribution` | День, витрина, платформа приложения, дистрибуция | Доля заказов конкретной пары платформа и дистрибуция |

Датасет объединяет три расчёта через `UNION ALL`. В каждом чарте задавайте один `fact_type`. Строки двух типов вкладов включают повторяющийся дневной знаменатель для каждой серии и нулевой числитель, если в серии за день на витрине нет заказов. Поэтому при выборе нескольких витрин знаменатели суммируются в пределах одной серии.

## Поля

| Поле | Содержание |
|---|---|
| `report_date` | `DATE(adb.orders.date_added)`, день оформления заказа |
| `store_id` | Витрина заказа из MID. `0` — штатная витрина, `-1` — метка отсутствующего значения. |
| `fact_type` | Вид расчёта из таблицы выше |
| `sales_channel` | `site`, `app`, `b2b`, `admin` или «Не определено». На строках вкладов всегда `app`. |
| `app_platform` | Нормализованная платформа, например `android`. Пустое значение отображается как «Не определено». |
| `distribution_channel` | Канал распространения приложения из метаданных проверенного ключа, например `rustore`. В строке вклада платформы отображается «Все каналы дистрибуции». |
| `orders_count` | Число заказов в группе `order_breakdown`. В строках вкладов — `NULL`. |
| `app_orders_count` | Число заказов приложения в группе или серии. На базовых строках других каналов — `0`. |
| `known_orders_count` | Число заказов с одним из четырёх распознанных каналов в группе `order_breakdown`. В строках вкладов — `NULL`. |
| `orders_denominator` | Все подходящие заказы в этот день на этой витрине, включая неопределённый канал. Присутствует в строках вкладов. |

## Метрики и чарты

| Метрика | Выражение | `fact_type` |
|---|---|---|
| Заказы | `SUM(orders_count)` | `order_breakdown` |
| Заказы приложения | `SUM(app_orders_count)` | `order_breakdown` |
| Доля приложения от всех заказов | `1.0 * SUM(app_orders_count) / NULLIF(SUM(orders_count), 0)` | `order_breakdown` |
| Доля приложения среди заказов с известным каналом | `1.0 * SUM(app_orders_count) / NULLIF(SUM(known_orders_count), 0)` | `order_breakdown` |
| Полнота атрибуции | `1.0 * SUM(known_orders_count) / NULLIF(SUM(orders_count), 0)` | `order_breakdown` |
| Вклад серии в заказы | `1.0 * SUM(app_orders_count) / NULLIF(SUM(orders_denominator), 0)` | один из двух типов вкладов, отдельно на каждую серию |

На [дашборде № 17](../dashboards/rawmid-zakazy-registratsii-i-tseli-prilozheniya.md) размещены таблица № 138 и графики количества, долей, вкладов платформ и дистрибуции. Фильтр витрины охватывает все пять чартов. Знаменатель доли от всех заказов охватывает все подходящие заказы за выбранные даты и витрины, включая строки без известного канала.

За 15 декабря в проверенном ночном снимке на витрине `0` было 13 заказов и два заказа приложения, на витринах `1` и `2` — по два заказа. Доля приложения составила 15,38% для витрины `0` и 11,76% по трём витринам. Повторная сверка MID и ADB подтвердила 13 заказов и два заказа приложения для витрины `0` в обоих источниках. Распределение включённых заказов по статусам отличается: MID — пять завершённых и восемь отправленных, ADB — один завершённый, десять отправленных и два укомплектованных. Причина изменения относительно прежнего контроля с 16 заказами по этим агрегатам остаётся неизвестной.

## SQL

```sql
WITH scoped_orders AS (
    SELECT
        DATE(o.date_added) AS report_date,
        COALESCE(o.store_id, -1) AS store_id,
        CASE
            WHEN LOWER(TRIM(o.sales_channel)) IN ('site', 'app', 'b2b', 'admin')
                THEN LOWER(TRIM(o.sales_channel))
            ELSE 'Не определено'
        END AS sales_channel,
        COALESCE(NULLIF(LOWER(TRIM(o.app_platform)), ''), 'Не определено') AS app_platform,
        COALESCE(NULLIF(LOWER(TRIM(o.distribution_channel)), ''), 'Не определено') AS distribution_channel,
        o.shop_order_id
    FROM adb.orders AS o
    WHERE o.date_added IS NOT NULL
      AND o.shop_order_id IS NOT NULL
      AND COALESCE(o.shop_customer_id, 0) NOT IN (
          59522, 50043, 17536, 90224, 107545, 76752, 84811,
          88147, 111661, 95888, 26278, 77219, 106532
      )
      AND NULLIF(TRIM(o.order_status), '') IS NOT NULL
      AND TRIM(o.order_status) NOT IN (
          'Отменен', 'Отмена (дублирующийся заказ)', 'Неудавшийся', 'Возврат',
          CONCAT('Возврат б', CHAR(92), 'у'), 'Возврат средств'
      )
), order_counts AS (
    SELECT
        report_date,
        store_id,
        sales_channel,
        app_platform,
        distribution_channel,
        COUNT(DISTINCT shop_order_id) AS orders_count
    FROM scoped_orders
    GROUP BY report_date, store_id, sales_channel, app_platform, distribution_channel
), day_store_totals AS (
    SELECT report_date, store_id, SUM(orders_count) AS orders_total
    FROM order_counts
    GROUP BY report_date, store_id
), app_order_counts AS (
    SELECT
        report_date,
        store_id,
        'app_platform_contribution' AS fact_type,
        app_platform,
        'Все каналы дистрибуции' AS distribution_channel,
        SUM(orders_count) AS app_orders_count
    FROM order_counts
    WHERE sales_channel = 'app'
    GROUP BY report_date, store_id, app_platform

    UNION ALL

    SELECT
        report_date,
        store_id,
        'app_distribution_contribution' AS fact_type,
        app_platform,
        distribution_channel,
        orders_count AS app_orders_count
    FROM order_counts
    WHERE sales_channel = 'app'
), app_breakdowns AS (
    SELECT DISTINCT fact_type, app_platform, distribution_channel
    FROM app_order_counts
)
SELECT
    report_date,
    store_id,
    'order_breakdown' AS fact_type,
    sales_channel,
    app_platform,
    distribution_channel,
    orders_count,
    CASE WHEN sales_channel = 'app' THEN orders_count ELSE 0 END AS app_orders_count,
    CASE WHEN sales_channel IN ('site', 'app', 'b2b', 'admin') THEN orders_count ELSE 0 END AS known_orders_count,
    NULL AS orders_denominator
FROM order_counts

UNION ALL

SELECT
    totals.report_date,
    totals.store_id,
    breakdown.fact_type,
    'app' AS sales_channel,
    breakdown.app_platform,
    breakdown.distribution_channel,
    NULL AS orders_count,
    COALESCE(app.app_orders_count, 0) AS app_orders_count,
    NULL AS known_orders_count,
    totals.orders_total AS orders_denominator
FROM day_store_totals AS totals
CROSS JOIN app_breakdowns AS breakdown
LEFT JOIN app_order_counts AS app
    ON app.report_date = totals.report_date AND app.store_id = totals.store_id
    AND app.fact_type = breakdown.fact_type AND app.app_platform = breakdown.app_platform
    AND app.distribution_channel = breakdown.distribution_channel
```
