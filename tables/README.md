# ADB Tables

## YouTube — RAWMID

| Таблица | Назначение |
|---|---|
| [youtube_analytics_fact](./youtube_analytics_fact.md) | Дневная динамика и трафик, страны и топ роликов за периоды |
| [youtube_video_dictionary](./youtube_video_dictionary.md) | Названия и даты публикации роликов |

## Data quality tables

| Таблица | Назначение |
|---|---|
| [analytics_data_quality_daily](./analytics_data_quality_daily.md) | Ежедневные результаты проверок качества аналитики |
| [mid_analytics_payment_event_outbox](./mid_analytics_payment_event_outbox.md) | ADB-зеркало payment outbox из MID/madeindream |
| [mid_analytics_payment_reconciliation](./mid_analytics_payment_reconciliation.md) | ADB-зеркало payment reconciliation из MID/madeindream |
| [mid_analytics_refund_event](./mid_analytics_refund_event.md) | ADB-зеркало refund/cancel events из MID/madeindream |

## Приложение RAWMID

| Таблица | Назначение |
|---|---|
| [rawmid_app_daily_snapshot](./rawmid_app_daily_snapshot.md) | Активность ключей и аккаунтов, Клуб, Шеф, V3 и лента по дням UTC |
| [advisor_v3_daily](./advisor_v3_daily.md) | Завершённые ходы и уникальные диалоги V3 по дням UTC и советникам |
| [club_members_daily](./club_members_daily.md) | Дневные замеры общего числа и действующих участников Клуба |

В этой папке описываем физические таблицы ADB, которые используются несколькими Superset-датасетами.

Такие таблицы лучше документировать отдельно, чтобы:

- не дублировать одну и ту же upstream-логику в каждом датасете;
- явно фиксировать источник, режим обновления и grain таблицы;
- упростить AI-агенту построение lineage между ETL, ADB и Superset.

## Таблицы

| Таблица | Назначение |
|---|---|
| [orders](orders.md) | Заказы магазина с привязкой к Яндекс.Метрике и CRM |
| [customers](customers.md) | Аккаунты покупателей и связь с CRM-контактами |
| [order_products](order_products.md) | Товары в заказах |
| [device_registration_events](device_registration_events.md) | События регистрации техники и атрибуция места покупки |
| [customer_sernum_daily](customer_sernum_daily.md) | Дневной снимок карточек техники по источникам |
| [metrika_goal_daily](metrika_goal_daily.md) | Дневные достижения целей, справочник целей и журнал загрузки |
| [app_device_metrics_daily](app_device_metrics_daily.md) | Дневные агрегаты активности приложения и впервые замеченных устройств |
| [orders_totals](orders_totals.md) | Финансовые строки итогов заказа |
