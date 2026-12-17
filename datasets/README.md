# Datasets

## Активность приложения RAWMID

| Датасет | ID | Назначение |
|---|---:|---|
| [app_device_metrics_daily](./app_device_metrics_daily.md) | `50` | DAU, MAU за 30 дней и впервые замеченные устройства по дням UTC и каналам дистрибуции |

## Когорты регистрации техники и повторные заказы

| Датасет | ID | Назначение |
|---|---:|---|
| [device_customer_cohorts_v1](./device_customer_cohorts_v1.md) | `46` | Когорты клиентов и переход с маркетплейсов на сайт и в приложение за 30 и 90 дней |
| [device_customer_repeat_orders_v1](./device_customer_repeat_orders_v1.md) | `47` | Повторные заказы по каналам и месяцам, аксессуары, запчасти и подтверждённая выручка по валютам |

## Каналы заказов и источники регистраций

| Датасет | Статус | Назначение |
|---|---|---|
| [order_channel_daily_v1](./order_channel_daily_v1.md) | Подготовлен к созданию | Заказы и подтверждённая нетто-выручка по дням и каналам |
| [customer_registration_daily_v1](./customer_registration_daily_v1.md) | Подготовлен к созданию | Завершённые регистрации по дням, источникам и методам |

## Data quality / attribution datasets

| Dataset | ID | Назначение |
|---|---:|---|
| [ad_order_attribution_v2](./ad_order_attribution_v2.md) | `31` | Order-level attribution dataset с `matched` / `unmatched` заказами |
| [analytics_data_quality_daily](./analytics_data_quality_daily.md) | `32` | Physical dataset качества данных аналитики |
| [payment_events_v2](./payment_events_v2.md) | `34` | Payment-v2 event-level diagnostics |
| [order_payments_v2](./order_payments_v2.md) | `35` | Канонический gross paid факт на grain `order_id + payment_id` |
| [payment_campaign_attribution_v2](./payment_campaign_attribution_v2.md) | `36` | Payment-level campaign attribution с `campaign_attribution_quality` |
| [payment_refund_events_v1](./payment_refund_events_v1.md) | `37` | Refund/cancel event-level dataset на grain `order_id + payment_id + refund_id` |
| [order_payment_net_v1](./order_payment_net_v1.md) | `39` | Payment-level gross/refund/net dataset на grain `order_id + payment_id` |
| [payment_campaign_net_attribution_v1](./payment_campaign_net_attribution_v1.md) | `38` | Campaign net attribution с наследованием bucket исходной оплаты |

В этой папке описываем датасеты Superset.

Датасет является центральной сущностью документации. Через него связываются источники, таблицы ADB, чарты и дашборды.

Для нового датасета используйте шаблон:

[../templates/dataset-template.md](../templates/dataset-template.md)

## Временные / сравнительные датасеты

После разбора customer objections по ROI/CAC добавлены две v2-версии:

| Dataset | ID | Назначение |
|---|---:|---|
| [ya_metrica_users_goals_detailed_v2](./ya_metrica_users_goals_detailed_v2.md) | `29` | Order-level attribution: один связанный заказ не должен размножаться по нескольким строкам Метрики |
| [ad_stats_and_roi_v2](./ad_stats_and_roi_v2.md) | `30` | Сравнительная версия ROI/выручки с дедупликацией выручки на уровне `shop_order_id` |

Старые datasets `15` и `18` оставлены в Superset: `15` как диагностический, `18` для сверки старых и новых показателей.
