# ADB Table: device_registration_events

---
type: adb_table
name: device_registration_events
schema: adb
database: ADB
updated_by:
  - php_cron:adb_cron_php
source_tables:
  - madeindream.customer_sernum_log
used_by_datasets:
  - device_customer_cohorts_v1
  - device_customer_repeat_orders_v1
  - device_registration_event_daily_v1
---

## Назначение и обновление

Зеркало записей `event_type = 'registration'` журнала MID. Одна строка соответствует `customer_sernum_log_id`, первичному ключу события. Этап `move_device_registration_events()` в [ADB cron](../ingestion/adb-cron-php.md#загрузка-данных-для-когорт-регистрации-техники) ежедневно заменяет снимок таблицы одной транзакцией InnoDB.

| Поле ADB | Источник и смысл |
|---|---|
| `customer_sernum_log_id` | Исходный ID события |
| `customer_sernum_id` | ID записи о зарегистрированном устройстве в MID |
| `customer_id` | ID аккаунта. Значение `0` обозначает гостевое событие. |
| `product_id` | ID модели или товара MID |
| `registered_at` | `customer_sernum_log.date_added2`, время регистрации техники |
| `registration_source` | `site`, `app` или `mcp` |
| `purchase_channel` | `rawmid`, `ozon`, `wb`, `yandex_market`, `kaspi`, `other` или `unknown` |
| `purchase_channel_source` | `order`, `shipment`, `customer` или `NULL` |
| `purchase_order_id` | ID заказа, связанного с покупкой, если подтверждён |
| `purchase_doc_id` | ID складского документа, если подтверждён |

## Использование

Когорты связывают `customer_id` со `shop_customer_id` в [adb.orders](orders.md). Гостевые события доступны для подсчёта регистраций. В клиентскую когорту входят события с положительным ID клиента. Первая подтверждённая дата событий в ADB — 13 декабря 2026 года.
