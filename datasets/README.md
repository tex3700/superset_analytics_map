# Datasets

## YouTube — RAWMID

| Датасет | ID | Назначение |
|---|---:|---|
| [youtube_channel_daily_v1](./youtube_channel_daily_v1.md) | `56` | Просмотры и время просмотра канала по дням YouTube |
| [youtube_traffic_daily_v1](./youtube_traffic_daily_v1.md) | `57` | Просмотры и минуты по дню и источнику трафика |
| [youtube_country_period_v1](./youtube_country_period_v1.md) | `58` | География просмотров за последний сохранённый интервал |
| [youtube_top_videos_period_v1](./youtube_top_videos_period_v1.md) | `59` | До 200 роликов за последний сохранённый интервал |

## Активность приложения RAWMID

| Датасет | ID | Назначение |
|---|---:|---|
| [app_device_metrics_daily](./app_device_metrics_daily.md) | `50` | DAU, MAU за 30 дней и впервые замеченные устройства по дням UTC и каналам дистрибуции |
| [rawmid_app_daily_snapshot_v1](./rawmid_app_daily_snapshot_v1.md) | `60` | Дневные снимки ключей, аккаунтов, Клуба, Шефа, V3 и ленты |
| [advisor_v3_daily](./advisor_v3_daily.md) | `61` | Завершённые ходы и дневные уникальные диалоги по советникам V3 |
| [club_members_daily](./club_members_daily.md) | `62` | Общее число и действующие участники Клуба на дату замера UTC |

## Когорты регистрации техники и повторные заказы

| Датасет | ID | Назначение |
|---|---:|---|
| [device_customer_cohorts_v1](./device_customer_cohorts_v1.md) | `46` | Когорты клиентов и переход с маркетплейсов на сайт и в приложение за 30 и 90 дней |
| [device_customer_repeat_orders_v1](./device_customer_repeat_orders_v1.md) | `47` | Повторные заказы по каналам и месяцам, аксессуары, запчасти и подтверждённая выручка по валютам |

## Каналы заказов и источники регистраций

| Датасет | ID | Назначение |
|---|---:|---|
| [order_channel_daily_v1](./order_channel_daily_v1.md) | `44` | Заказы и подтверждённая нетто-выручка по дням и каналам |
| [customer_registration_daily_v1](./customer_registration_daily_v1.md) | `45` | Завершённые регистрации по дням, источникам и методам |
| [marketing_order_attribution_daily_v1](./marketing_order_attribution_daily_v1.md) | `52` | Заказы по витринам и каналам, доли приложения и вклады платформ |
| [customer_record_created_daily_v1](./customer_record_created_daily_v1.md) | `53` | Создание клиентских записей по дням и источникам |
| [customer_sernum_card_daily_v1](./customer_sernum_card_daily_v1.md) | `54` | Карточки техники по дням и источникам |
| [device_registration_event_daily_v1](./device_registration_event_daily_v1.md) | `55` | События регистрации техники по дням и источникам |
| [metrika_goal_daily_v1](./metrika_goal_daily_v1.md) | `51` | Достижения шести целей приложения в Метрике по дням |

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
