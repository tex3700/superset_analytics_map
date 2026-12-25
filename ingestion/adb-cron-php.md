# Ingestion: ADB cron PHP

---
type: ingestion
name: adb_cron_php
tool: php_cron
schedule: daily 06:30 Europe/Moscow
source:
  - mid_database
  - crm_database
writes_to:
  - adb.orders
  - adb.orders_utm
  - adb.mid_analytics_payment_event_outbox
  - adb.mid_analytics_refund_event
  - adb.mid_analytics_payment_reconciliation
  - adb.orders_totals
  - adb.order_products
  - adb.device_registration_events
  - adb.app_device_metrics_daily
  - adb.customer_sernum_daily
  - adb.advisor_v3_daily
  - adb.advisor_v3_daily_load_state
  - adb.club_members_daily
  - adb.customers
  - adb.customer_properties
  - adb.contact_events
  - adb.forms
  - adb.task_properties
  - adb.call_tracking
  - adb.mart_lids
  - adb.ym_abandoned_orders
  - adb.marketplace_products
---

## Назначение

PHP cron script обновляет часть таблиц ADB из внутренних баз MID и CRM.

Для текущего датасета `ya_metrica_users_goals_detailed` важны таблицы:

- [adb.orders](../tables/orders.md)
- [adb.order_products](../tables/order_products.md)
- [adb.orders_totals](../tables/orders_totals.md)

Они используются в virtual SQL датасета для связывания пользователей Яндекс.Метрики с заказами, товарами и суммами заказов.

## Техническая информация

- Код: production PHP cron `adb.php` в CRM
- Класс: `ControllerCronAdb`
- URL запуска: `https://crm.madeindream.com/admin/index.php?route=cron/adb`
- Расписание: ежедневно в 06:30
- Лог: `DIR_LOGS . 'adb.log'`
- Лимит времени выполнения: `2400` секунд
- Memory limit: `2G`

## Подключения

Скрипт подключается к трем базам:

| Логическое имя | Назначение | База |
|---|---|---|
| `mid_db` | интернет-магазин / MID | `madeindream` |
| `crm_db` | CRM | `crm_mid2` |
| `adb` | аналитическая база | `adb` |

Пароли и секреты не документируются.

## Основной порядок выполнения

```text
move_orders
move_orders_utm
move_mid_payment_event_outbox
move_mid_refund_event
move_mid_payment_reconciliation
move_orders_totals
move_order_products
move_mp_monitoring_prices
move_customers
move_customer_properties
add_contact_id_to_customer
move_contact_events
move_forms
move_task_properties
move_call_tracking
update_mart_lids
update_ym_abandoned_orders
update_marketplace_product_matches
move_device_registration_events
move_app_device_metrics_daily
move_customer_sernum_daily
move_advisor_v3_daily
move_club_members_daily
```

## Таблицы, важные для Яндекс.Метрики

### [adb.orders](../tables/orders.md)

Функция: `move_orders`

Режим обновления:

```text
TRUNCATE -> batch INSERT
```

Источник:

- MID table `order`
- CRM task status из `crm_task` / `crm_task_status`
- CRM executor из `crm_task_grant` / `crm_user`

Ключевые поля для аналитики:

| Поле ADB | Значение |
|---|---|
| `shop_order_id` | ID заказа магазина |
| `ym_uid` | `_ym_uid`, извлеченный из cookie заказа |
| `date_added` | дата создания заказа |
| `date_modified` | дата изменения заказа |
| `order_status` | статус заказа |
| `crm_task_id` | связанная CRM-задача |
| `total` | сумма заказа |
| `crm_task_status` | статус задачи CRM |
| `manager` | исполнитель CRM-задачи |

### [adb.order_products](../tables/order_products.md)

Функция: `move_order_products`

Режим обновления:

```text
TRUNCATE -> batch INSERT
```

Источник:

- MID table `order_product`
- MID product/category mapping для категорий товаров

Использование в датасете `ya_metrica_users_goals_detailed`:

```sql
SELECT
    shop_order_id,
    SUM(quantity) AS product_quantity,
    SUM(price) AS total_price
FROM order_products
GROUP BY shop_order_id
```

### [adb.orders_totals](../tables/orders_totals.md)

Функция: `move_orders_totals`

Режим обновления:

```text
TRUNCATE -> batch INSERT
```

Источник:

- MID table `order_total`
- дополнительная строка `code = 'cost'` рассчитывается как `SUM(product.cost * quantity)` по заказу.

Использование в датасете `ya_metrica_users_goals_detailed`:

```sql
SELECT
    shop_order_id,
    MAX(value) AS total_value
FROM orders_totals
WHERE code = 'total'
GROUP BY shop_order_id
```

## Таблицы payment measurement v2

### [adb.mid_analytics_payment_event_outbox](../tables/mid_analytics_payment_event_outbox.md)

Функция: `move_mid_payment_event_outbox`

Режим обновления:

```text
TRUNCATE -> batch INSERT
```

Источник:

- MID table `analytics_payment_event_outbox`

Назначение:

- перенос `order_paid`, `order_paid_v2`, `purchase_paid`;
- сохранение `order_id`, `payment_id`, `paid_at`, `amount`, `currency`;
- сохранение `client_id`, `yclid`, UTM и `attribution_trust`;
- контроль доставки через `status`, `last_http_code`, `sent_at`.

### [adb.mid_analytics_payment_reconciliation](../tables/mid_analytics_payment_reconciliation.md)

Функция: `move_mid_payment_reconciliation`

Режим обновления:

```text
TRUNCATE -> batch INSERT
```

Источник:

- MID table `analytics_payment_reconciliation`

Назначение:

- контроль read-back и доставки payment-событий;
- флаги `purchase_seen`, `goal_readback_ok`, `classification`, `reconciled_status`;
- сверка суммы/валюты с outbox на уровне payment-v2 datasets.

### [adb.mid_analytics_refund_event](../tables/mid_analytics_refund_event.md)

Функция: `move_mid_refund_event`

Режим обновления:

```text
TRUNCATE -> batch INSERT
```

Источник:

- MID table `analytics_refund_event`

Назначение:

- перенос `order_refund_v1` и `order_cancelled_v1`;
- сохранение `order_id`, `payment_id`, `refund_id`, `refunded_at`, `refund_amount`, `currency`;
- основа для `payment_refund_events_v1`, `order_payment_net_v1`, `payment_campaign_net_attribution_v1`.

## Особенности

- Перед основными операциями скрипт отключает `FOREIGN_KEY_CHECKS` и `UNIQUE_CHECKS`, после выполнения включает обратно.
- Большая часть таблиц пересобирается полностью через `TRUNCATE`.
- Этапы выполнения логируются в `adb.log` через `log_stage`.
- Для `orders.ym_uid` значение извлекается из `_ym_uid` внутри `ym_cookie`.

## Атрибуция заказов и регистраций MID

`move_orders` передаёт `store_id`, `sales_channel`, `app_platform` и `distribution_channel` из MID `order` в `adb.orders`. `move_customers` передаёт `registered`, `registration_source`, `registration_method`, `registration_platform` и `registered_at` из MID `customer` в `adb.customers`. Загрузка сохраняет исходные `NULL`.

Перед первым `TRUNCATE` загрузка проверяет наличие полей в обеих базах. При ошибке `move_orders` или `move_customers` cron завершает запуск с ошибкой соответствующего этапа. Атрибуция используется в датасетах [каналов заказов № 44](../datasets/order_channel_daily_v1.md) и [завершённых регистраций № 45](../datasets/customer_registration_daily_v1.md).

В первой проверенной ночной загрузке новой атрибуции за 15 декабря витрины `0`, `1` и `2` имели 13, 2 и 2 заказа в периметре фильтров. Два заказа приложения относятся к витрине `0`. За 18 декабря по источнику `Site` подтверждены 27 созданных записей, из них 16 без `registered_at`. По источнику `Mobile APP` — две записи, одна без `registered_at`. Поля используют датасеты [заказов № 52](../datasets/marketing_order_attribution_daily_v1.md) и [созданных записей № 53](../datasets/customer_record_created_daily_v1.md).

## Загрузка данных для когорт регистрации техники

CRM-развёртывание `41c20efd9` дополнило штатный cron тремя операциями:

- `move_orders()` выгружает `order.marketplace` и `order.order_status_id` в [adb.orders](../tables/orders.md).
- `move_order_products()` выгружает `product_id` и классифицирует позиции по настройкам MID с учётом `order.store_id`. Результат — признаки `is_accessory` и `is_spare_part` в [adb.order_products](../tables/order_products.md).
- `move_device_registration_events()` берёт записи `event_type = 'registration'` из `madeindream.customer_sernum_log`, переносит `date_added2` в `registered_at` и сохраняет [снимок событий](../tables/device_registration_events.md) одной транзакцией. При сбое чтения или вставки предыдущий снимок сохраняется.

Наличие событий от 13 декабря 2026 года и заполнение полей заказов и товаров подтверждены запросами пользователя в ADB. Эти данные питают [когорты клиентов](../datasets/device_customer_cohorts_v1.md) и [повторные заказы](../datasets/device_customer_repeat_orders_v1.md).

## Загрузка метрик активности приложения

В конце прогона `ControllerCronAdb::index()` вызывает `RawmidAppDeviceMetricsDaily::refresh()` из `www/system/library/rawmid_app_device_metrics_daily.php`. Успешный этап отмечается в `adb.log` как `move_app_device_metrics_daily`.

- SQL в MID считает уникальные устройства по фактам `app_device_activity`. В общий итог `all` каждое устройство входит один раз за соответствующее окно, даже при активности в нескольких каналах.
- История `app_api_keys` используется для определения первого наблюдаемого выпуска ключа по `(created_at, api_key_id)`. Запрос выполняется в UTC. Для каждого устройства берутся дата и канал только одного ключа.
- Метрики вошедших аккаунтов используют `app_customer_activity` с исключением `app_test_customer`. Для запуска этого расчёта в загрузчике задаётся первый подтверждённый полный день UTC для аккаунтов. Значения публикуются в `all`.

Загрузчик обрабатывает завершившиеся дни UTC, восстанавливает пропуски и пересчитывает последние три дня активности. В [adb.app_device_metrics_daily](../tables/app_device_metrics_daily.md) записываются готовые агрегаты в одной транзакции под блокировкой от параллельного запуска. Из таблицы читает [датасет № 50](../datasets/app_device_metrics_daily.md).

## Загрузка карточек техники

После метрик активности `move_customer_sernum_daily()` читает карточки MID `customer_sernum` при `who_add = 'ЛК'`, группирует их по `DATE(date_added)` и нормализованному `registration_source`. Этап атомарно заменяет [дневной снимок ADB](../tables/customer_sernum_daily.md) под именованной блокировкой. В `adb.log` успешная запись отмечается как `move_customer_sernum_daily`.

## Загрузка метрик советников V3

`move_advisor_v3_daily()` читает агрегаты завершённых ходов V3 по UTC-дню и советнику из MID. Первый прогон берёт доступную историю за завершённые сутки. Последующие прогоны обновляют 14 последних завершённых дней UTC и пропущенные дни при более длинном перерыве, если исходные данные доступны в MID.

Под именованной блокировкой этап заменяет окно в [`adb.advisor_v3_daily`](../tables/advisor_v3_daily.md) и обновляет `adb.advisor_v3_daily_load_state` в той же транзакции. Успешный этап отмечается в журнале как `stage: move_advisor_v3_daily`.

Первая загрузка подтверждена строкой служебной таблицы с `loaded_at_utc = 2026-12-24 23:38:58`, `data_through_utc = 2026-12-23` и пустой нижней границей первого окна. В ADB 50 строк и 566 ходов. Сверка по 21–23 декабря совпала по 12 строкам MID и ADB. Текущий общий итог MID в 672 хода охватывал период по 24 декабря включительно. Для сравнения общих сумм нужна единая исключающая граница.

## Загрузка численности Клуба

`move_club_members_daily()` одним запросом читает из MID дату и время замера UTC, общее число участников Клуба и число действующих. [Таблица `adb.club_members_daily`](../tables/club_members_daily.md) хранит последний замер за каждые UTC-сутки. Успешный этап отмечается в `adb.log` как `stage: move_club_members_daily`.

Первый замер в ADB — 24 декабря 2026 года в 23:38:58 UTC, 4 320 участников и 4 319 действующих. Значения совпали с контрольным запросом MID того же дня. Приёмку обоих этапов провели по данным ADB и сверочным запросам MID. Доступа к `adb.log` для проверки времени старта нет. Фактическая запись в ADB соответствует 02:38:58 МСК 25 декабря.
