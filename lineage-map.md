# Data Lineage Map

Этот файл содержит общую карту движения данных: от первичных источников до дашбордов Superset.

Заполняем его постепенно по мере описания реальных источников, загрузок, датасетов и чартов.

## Общий шаблон

```text
Источник данных
  -> процесс загрузки
  -> таблица / view в ADB
  -> Superset dataset
  -> Superset chart
  -> Superset dashboard
```

## Карта зависимостей

```text
Yandex Metrika API
  -> n8n workflow: Yandex metrica stats UTM and Users
  -> ADB.adb.ya_metrica_daily_stats
  -> Superset dataset: ya_metrica_daily_stats (id=14)
  -> Chart: Метрика по источникам (id=42)
  -> Dashboard: Поведенческий из Яндекс.Метрики (id=12)

Yandex Metrika API
  -> n8n workflow: Yandex metrica stats UTM and Users
  -> ADB.adb.ya_metrica_daily_stats
  -> Superset dataset: ya_metrica_daily_stats (id=14)
  -> Chart: Доля трафика по девайсам (id=57)
  -> Dashboard: Поведенческий из Яндекс.Метрики (id=12)

Yandex Metrika API
  -> n8n workflow: Yandex metrica stats UTM and Users
  -> ADB.adb.ya_metrica_users_goals_detailed
  -> Superset virtual dataset: ya_metrica_users_goals_detailed (id=15)
  -> Chart: Метрика по пользователям достигшим цели (id=43)
  -> Dashboard: Поведенческий из Яндекс.Метрики (id=12)

MID / CRM databases
  -> PHP cron: adb.php, daily 06:30
  -> ADB.adb.orders + ADB.adb.order_products + ADB.adb.orders_totals
  -> Superset virtual dataset: ya_metrica_users_goals_detailed (id=15)
  -> Chart: Выручка по источникам (id=45)
  -> Dashboards: Поведенческий из Яндекс.Метрики (id=12), Детализация по рекламным платформам (id=13)

MID database
  -> PHP cron: adb.php, daily 06:30
  -> ADB.adb.order_products
  -> Superset virtual dataset: order_products_ym (id=16)
  -> Chart: Товары в заказе (id=44)
  -> Dashboards: Поведенческий из Яндекс.Метрики (id=12), Детализация по продажам и воронке лидов (id=14)

Yandex Metrika API
  -> n8n workflow: Yandex metrica stats UTM and Users
  -> ADB.adb.ya_metrica_users_goals_detailed
  -> Superset virtual dataset: ya_metrica_users_goals_detailed (id=15)
  -> Chart: Доля трафика по источнику первого визита (id=56)
  -> Dashboard: Поведенческий из Яндекс.Метрики (id=12)

Yandex Direct via Yandex Metrika API
  -> n8n workflow: Advertisings stats
  -> ADB.adb.ad_direct_spend_and_goals_daily
  -> Superset virtual dataset: yandex_direct_spend_and_stats_daily (id=17)
  -> Chart: Яндекс Директ общая статистика (id=46)
  -> Dashboard: Детализация по рекламным платформам (id=13)

Yandex Direct via Yandex Metrika API
  -> n8n workflow: Advertisings stats
  -> ADB.adb.ad_direct_spend_and_goals_daily + ADB.adb.ad_spend_daily
  -> Superset virtual dataset: yandex_direct_spend_and_stats_daily (id=17)
  -> Chart: Статистика Яндекс Директ (id=47)
  -> Dashboard: Детализация по рекламным платформам (id=13)

Yandex Direct via Yandex Metrika API
  -> n8n workflow: Advertisings stats
  -> ADB.adb.ad_direct_spend_and_goals_daily + ADB.adb.ad_spend_daily
  -> Superset virtual dataset: yandex_direct_spend_and_stats_daily (id=17)
  -> Chart: Средняя стоимость целей Яндекс Директ (id=48)
  -> Dashboard: Детализация по рекламным платформам (id=13)

Yandex Direct via Yandex Metrika API + Yandex Metrika users/goals + MID / CRM orders
  -> n8n workflow: Advertisings stats + Yandex metrica stats UTM and Users + PHP cron adb.php
  -> ADB.adb.ad_spend_daily + ADB.adb.ya_metrica_users_goals_detailed + ADB.adb.orders + ADB.adb.orders_totals
  -> Superset virtual dataset: ad_stats_and_roi (id=18)
  -> Charts: Статистические данные по рекламным площадкам (id=49), ROI по площадкам (id=50), Выручка по площадкам (id=51), Рекламные расходы за период (id=52), Выручка с площадок за период (id=53), Усредненный ROI по всем площадкам (id=54), Статистика ROI Яндекс Директ (id=55)
  -> Dashboard: Детализация по рекламным платформам (id=13)

Yandex Metrika API + MID / CRM orders
  -> n8n workflow: Yandex metrica stats UTM and Users + PHP cron adb.php
  -> ADB.adb.ya_metrica_users_goals_detailed + ADB.adb.orders + ADB.adb.order_products + ADB.adb.orders_totals
  -> Superset virtual dataset: ya_metrica_users_goals_detailed_v2 (id=29)
  -> Charts: Метрика по пользователям достигшим цели ymugdV2 (id=105), Доля трафика по источнику первого визита ymugdV2 (id=106), Выручка по источникам ymugdV2 (id=107)
  -> Purpose: comparison / corrected order-level attribution

Yandex Direct via Yandex Metrika API + Yandex Metrika users/goals + MID / CRM orders
  -> n8n workflow: Advertisings stats + Yandex metrica stats UTM and Users + PHP cron adb.php
  -> ADB.adb.ad_spend_daily + ADB.adb.ya_metrica_users_goals_detailed + ADB.adb.orders + ADB.adb.orders_totals
  -> Superset virtual dataset: ad_stats_and_roi_v2 (id=30)
  -> Charts: Статистика ROI Яндекс Директ adsarV2 (id=98), ROI по площадкам adsarV2 (id=99), Усредненный ROI по всем площадкам adsarV2 (id=100), Выручка с площадок за период adsarV2 (id=101), Рекламные расходы за период adsarV2 (id=102), Статистические данные по рекламным площадкам adsarV2 (id=103), Выручка по площадкам adsarV2 (id=104)
  -> Purpose: comparison / ROI revenue overcount fix

MID / CRM orders + Yandex Metrika users/goals
  -> PHP cron adb.php + n8n workflow: Yandex metrica stats UTM and Users
  -> ADB.adb.orders + ADB.adb.orders_totals + ADB.adb.ya_metrica_users_goals_detailed
  -> Superset virtual dataset: ad_order_attribution_v2 (id=31)
  -> Chart: Не агрегированные данные по заказам с рекламных площадок (id=108)
  -> Dashboard: Детализация по рекламным платформам (id=13)

ADB quality checks
  -> n8n workflow: Analytics data quality
  -> MySQL procedure: adb.refresh_analytics_data_quality_daily
  -> ADB.adb.analytics_data_quality_daily
  -> Superset physical dataset: analytics_data_quality_daily (id=32)
  -> Charts: 109, 110, 111, 112, 113, 114, 115, 116, 117, 118
  -> Dashboard: Качество данных аналитики (id=16)

MID payment measurement v2
  -> PHP cron: adb.php, daily 06:30
  -> ADB.adb.mid_analytics_payment_event_outbox + ADB.adb.mid_analytics_payment_reconciliation
  -> ADB views: payment_events_v2 + order_payments_v2 + payment_campaign_attribution_v2
  -> Superset datasets: payment_events_v2 (id=34), order_payments_v2 (id=35), payment_campaign_attribution_v2 (id=36)
  -> Charts: События payment outbox и сверка (id=120), Канонические оплаты payment v2 (id=121), Атрибуция оплат по рекламным кампаниям (id=122)
  -> Purpose: payment fact by first operator_verified order_paid_v2; order_amount and verified_received_amount are separated; proven campaign revenue uses amount_received only for exact/partial amount_quality; untrusted/unknown/base_currency retained as separate buckets

MID refund/cancel v1
  -> PHP cron: adb.php, daily 06:30
  -> ADB.adb.mid_analytics_refund_event
  -> ADB views: payment_refund_events_v1 + order_payment_net_v1 + payment_campaign_net_attribution_v1
  -> Superset datasets: payment_refund_events_v1 (id=37), order_payment_net_v1 (id=39), payment_campaign_net_attribution_v1 (id=38)
  -> Purpose: accepted order_refund_v1 decreases verified gross received revenue; order_cancelled_v1 is non-financial; refund inherits source payment attribution bucket; unmatched refunds remain unattributed

MID payment measurement v2 + ADB quality checks
  -> PHP cron: adb.php + n8n workflow: Analytics data quality
  -> ADB.adb.mid_analytics_payment_event_outbox + ADB.adb.mid_analytics_payment_reconciliation
  -> MySQL procedure: adb.refresh_analytics_data_quality_daily
  -> ADB.adb.analytics_data_quality_daily
  -> Superset dataset: analytics_data_quality_daily (id=32)
  -> Purpose: trusted/untrusted read-back, missing purchase_paid, amount/currency mismatch, amount_quality buckets, currency-safe order/received amounts, post-fix ClientID quality

MID / CRM databases + Yandex Metrika users/goals
  -> PHP cron adb.php + n8n workflow: Yandex metrica stats UTM and Users
  -> ADB.adb.orders + ADB.adb.customers + ADB.adb.contact_events + ADB.adb.orders_totals + ADB.adb.ya_metrica_users_goals_detailed
  -> Superset virtual dataset: mart_lid_orders (id=19)
  -> Charts: Аналитика лидов по заказам (id=58), Общая выручка за период (id=60), Общая прибыль за период (id=61), Динамика выручка и прибыль по дням (id=62), Новые и лояльные покупатели за период (id=63), Количество заказов за период (id=64), Среднее время от регистрации лида до первого заказа (id=65), Средний чек AOV (id=70), Распределение менеджеров по заказам (id=74)
  -> Dashboard: Детализация по продажам и воронке лидов (id=14)

CRM database
  -> PHP cron adb.php, function update_mart_lids
  -> ADB.adb.mart_lids
  -> Superset physical dataset: mart_lids (id=20)
  -> Charts: Детализация по лидам (id=59), Источники лидов по CRM за период (id=69), Распределение менеджеров по лидам (id=75)
  -> Dashboard: Детализация по продажам и воронке лидов (id=14)

CRM leads + MID orders
  -> PHP cron adb.php
  -> ADB.adb.mart_lids + ADB.adb.orders
  -> Superset virtual dataset: con_lids_orders (id=21)
  -> Chart: Отношение Заказы - Лиды (id=72)
  -> Dashboard: Детализация по продажам и воронке лидов (id=14)

CRM leads + customers + MID orders
  -> PHP cron adb.php
  -> ADB.adb.mart_lids + ADB.adb.customers + ADB.adb.orders
  -> Superset virtual dataset: rel_lid_orders (id=22)
  -> Chart: Конверсия (Лид -> Заказ) (id=73)
  -> Dashboard: Детализация по продажам и воронке лидов (id=14)

CRM abandoned order leads + MID abandoned orders + Yandex Metrika users/goals
  -> PHP cron adb.php + n8n workflow: Yandex metrica stats UTM and Users
  -> ADB.adb.mart_lids + ADB.adb.ym_abandoned_orders + ADB.adb.orders + ADB.adb.ya_metrica_users_goals_detailed
  -> Superset virtual dataset: source_abadoned_orders (id=23)
  -> Charts: Брошенные заказы с привязкой к источнику (id=76), Источники по брошенным заказам (id=77)
  -> Dashboard: Детализация по продажам и воронке лидов (id=14)
```

## Каналы заказов и источники регистраций MID

Датасеты № 44 и № 45 используют поля атрибуции из [загрузки MID → ADB](ingestion/adb-cron-php.md#атрибуция-заказов-и-регистраций-mid).

```text
MID order.sales_channel / app_platform / distribution_channel
  -> PHP cron adb.php: move_orders
  -> adb.orders + adb.order_payment_net_v1
  -> Superset virtual dataset: order_channel_daily_v1 (id=44)

MID customer.registration_source / registration_method / registration_platform / registered_at
  -> PHP cron adb.php: move_customers
  -> adb.customers
  -> Superset virtual dataset: customer_registration_daily_v1 (id=45)
```

## Заказы, регистрации и цели приложения RAWMID

```text
MID order: store_id / sales_channel / app_platform / distribution_channel
  -> CRM move_orders -> adb.orders
  -> marketing_order_attribution_daily_v1 (id=52) -> charts 138, 142, 143, 144, 148

MID customer: date_added / registered
  -> CRM move_customers -> adb.customers
  -> customer_record_created_daily_v1 (id=53) -> charts 139, 145

MID customer: registered_at / registration_source / registration_method / registration_platform
  -> CRM move_customers -> adb.customers
  -> customer_registration_daily_v1 (id=45) -> chart 149

MID customer_sernum: date_added / registration_source
  -> CRM move_customer_sernum_daily -> adb.customer_sernum_daily
  -> customer_sernum_card_daily_v1 (id=54) -> charts 140, 146

MID customer_sernum_log: date_added2 / registration_source
  -> CRM move_device_registration_events -> adb.device_registration_events
  -> device_registration_event_daily_v1 (id=55) -> charts 141, 150

Yandex Metrika 19444381: six daily goal reaches
  -> n8n RAWMID — дневные достижения целей Метрики
  -> adb.metrika_goal_daily + adb.metrika_goal_dictionary
  -> metrika_goal_daily_v1 (id=51) -> charts 137, 147, 151
```

Шесть датасетов MID и Метрики показаны в 15 чартах на опубликованном [дашборде № 17](dashboards/rawmid-zakazy-registratsii-i-tseli-prilozheniya.md).

## YouTube — RAWMID

```text
YouTube Analytics API @rawmid + YouTube Data API videos.list
  -> n8n RAWMID — YouTube Analytics → ADB
  -> adb.youtube_analytics_fact + adb.youtube_video_dictionary
  -> youtube_channel_daily_v1 (id=56) -> chart 152
  -> youtube_traffic_daily_v1 (id=57) -> chart 153
  -> youtube_country_period_v1 (id=58) -> chart 154
  -> youtube_top_videos_period_v1 (id=59) -> chart 155
  -> dashboard 18
```

[Загрузка YouTube](ingestion/rawmid-youtube-analytics-daily.md) пишет статусы в `adb.marketing_analytics_load_run`. На [дашборде № 18](dashboards/youtube-rawmid.md) фильтр «Период YouTube (PT)» охватывает дневные чарты № 152 и 153. Страны и топ отображают последний доступный интервал каждого отчёта.

## Дневной срез приложения RAWMID

MID → [workflow RAWMID App Daily Snapshot](ingestion/rawmid-app-daily-snapshot.md) → [adb.rawmid_app_daily_snapshot](tables/rawmid_app_daily_snapshot.md) → [датасет № 60](datasets/rawmid_app_daily_snapshot_v1.md) → [таблица № 156](charts/rawmid-app-snapshot-overview.md) и графики № 159–166 → [дашборд № 19](dashboards/rawmid-app-club-advisors-feed.md). В контрольной сверке есть снимок за 23 декабря 2026 года UTC.

MID `oc_ai_advisor_v3_turn` → [этап `move_advisor_v3_daily` в cron CRM](ingestion/adb-cron-php.md#загрузка-метрик-советников-v3) → [`adb.advisor_v3_daily`](tables/advisor_v3_daily.md) → [датасет № 61](datasets/advisor_v3_daily.md) → [ходы № 167](charts/advisor-v3-committed-turns.md) и [дневные диалоги № 168](charts/advisor-v3-distinct-dialogs-daily.md) → [дашборд № 19](dashboards/rawmid-app-club-advisors-feed.md). Первая загрузка охватывает завершённые сутки по 23 декабря 2026 года UTC. Сверка 21–23 декабря по советникам совпала с MID.

MID `customer` → [этап `move_club_members_daily` в cron CRM](ingestion/adb-cron-php.md#загрузка-численности-клуба) → [`adb.club_members_daily`](tables/club_members_daily.md) → [датасет № 62](datasets/club_members_daily.md) → [чарт № 169](charts/club-members-daily.md) → [дашборд № 19](dashboards/rawmid-app-club-advisors-feed.md). Первый замер в ADB подтверждён за 24 декабря 2026 года UTC.

## Когорты регистрации техники и повторные заказы

```text
MID customer_sernum_log (registration) + order
  -> CRM adb.php: move_device_registration_events + move_orders
  -> adb.device_registration_events + adb.orders
  -> Superset virtual dataset: device_customer_cohorts_v1 (id=46)
  -> Table: Когорты клиентов по первой покупке и регистрации техники (id=132)

MID registration + order + order_product + product_to_category + category + setting
  -> CRM adb.php: move_device_registration_events + move_orders + move_order_products
  -> adb.device_registration_events + adb.orders + adb.order_products + adb.order_payment_net_v1
  -> Superset virtual dataset: device_customer_repeat_orders_v1 (id=47)
  -> Table: Повторные заказы клиентов по когортам (id=133)
```

Параметры созданных таблиц и рекомендации для будущего дашборда приведены в карточках [датасета когорт](datasets/device_customer_cohorts_v1.md) и [датасета повторных заказов](datasets/device_customer_repeat_orders_v1.md).

## Активность приложения RAWMID

```text
MID app_device_activity + app_api_keys
MID app_customer_activity + app_test_customer для настроенного покрытия аккаунтов
  -> агрегатные SQL-запросы в MID из CRM adb.php: move_app_device_metrics_daily
  -> adb.app_device_metrics_daily
  -> Superset physical dataset: app_device_metrics_daily (id=50)
  -> Table: просмотр метрик активности приложения (id=136)
```

Из датасета № 50 на [дашборде № 19](dashboards/rawmid-app-club-advisors-feed.md) построены [DAU и MAU устройств № 157](charts/rawmid-app-device-dau-mau.md) и [впервые замеченные устройства по каналам № 158](charts/rawmid-app-new-devices-by-channel.md). Определения метрик собраны в [карточке датасета](datasets/app_device_metrics_daily.md).

## Нерешенные вопросы

- TODO: определить полный список источников данных.
- TODO: определить полный список n8n workflow.
- TODO: определить полный список PHP cron jobs.
- TODO: выгрузить список Superset datasets.
- TODO: выгрузить список Superset charts и dashboards.
