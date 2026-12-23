# ADB Table: app_device_metrics_daily

---
type: adb_table
name: app_device_metrics_daily
schema: adb
database: ADB
updated_by:
  - php_cron:adb_cron_php
source_tables:
  - madeindream.app_device_activity
  - madeindream.app_api_keys
  - madeindream.app_customer_activity
  - madeindream.app_test_customer
used_by_datasets:
  - app_device_metrics_daily
---

## Назначение и уровень детализации

Итоговая таблица InnoDB с агрегатами активности приложения и впервые замеченными устройствами. Первичный ключ — `(report_date, distribution_channel)`. Идентификаторы устройств и аккаунтов участвуют в подсчёте внутри MID. В ADB попадают только дата, канал, числовые показатели и служебные отметки времени.

Таблица обновляется ежедневно в 06:30 по Москве на этапе `move_app_device_metrics_daily` [CRM cron](../ingestion/adb-cron-php.md#загрузка-метрик-активности-приложения). В Superset используется [физическим датасетом № 50](../datasets/app_device_metrics_daily.md).

## Поля

| Поле | Что содержит |
|---|---|
| `report_date` | Завершившийся календарный день UTC |
| `distribution_channel` | Код канала, `unknown` или общий итог `all` |
| `dau_devices` | Уникальные активные устройства за день. Источник — `app_device_activity`. |
| `mau_30_devices` | Уникальные активные устройства в интервале от `report_date − 29` до `report_date` включительно |
| `new_devices` | Уникальные устройства, у которых самый ранний подходящий сохранённый ключ выпущен в день отчёта. Канал берётся из этого ключа. |
| `dau_customers` | Активные вошедшие аккаунты за день. Только `all`, с исключением ID из `app_test_customer`. |
| `mau_30_customers` | Активные вошедшие аккаунты за 30 дней. Только `all`, с исключением ID из `app_test_customer`. |
| `device_first_full_day_utc` | Первый полный день покрытия активности устройств, `2026-12-18` |
| `customer_first_full_day_utc` | Первый подтверждённый полный день покрытия активности аккаунтов, `NULL` до его настройки |
| `calculated_at_utc` | Время формирования снимка в CRM |
| `loaded_at_utc` | Время начала записи снимка в ADB |

При формировании снимка пересчитываются пропущенные дни и последние три завершившихся дня активности. Первые ключи устройств заново агрегируются по всей сохранённой истории. Таблица заменяется одной транзакцией. Сбой чтения или вставки сохраняет предыдущий снимок.

## Контрольные запросы

Свежесть снимка и первые даты, для которых появились значения:

```sql
SELECT
    COUNT(*) AS report_days,
    MAX(report_date) AS last_report_date,
    MIN(CASE WHEN dau_devices IS NOT NULL THEN report_date END) AS first_dau_date,
    MIN(CASE WHEN mau_30_devices IS NOT NULL THEN report_date END) AS first_mau_date,
    MAX(loaded_at_utc) AS loaded_at_utc
FROM adb.app_device_metrics_daily
WHERE distribution_channel = 'all';
```

Сверка впервые замеченных устройств. Ожидается пустой результат:

```sql
SELECT report_date
FROM adb.app_device_metrics_daily
GROUP BY report_date
HAVING SUM(CASE WHEN distribution_channel = 'all' THEN 1 ELSE 0 END) <> 1
    OR SUM(CASE WHEN distribution_channel = 'all' THEN new_devices ELSE 0 END)
    <> SUM(CASE WHEN distribution_channel <> 'all' THEN new_devices ELSE 0 END);
```

## Результат первой сверки в ADB

В проверенном снимке от `2026-12-19 23:38:55` UTC было 315 отчётных дат в строках `all`. Последняя дата снимка и первая дата со значением DAU — `2026-12-18`. MAU оставался `NULL` до накопления полного 30-дневного окна. Контроль строк `all` и суммы впервые замеченных устройств по каналам вернул пустой результат.

На момент записи снимка 19 декабря ещё продолжалось по UTC. После штатного прогона 20 декабря в 06:30 МСК ожидается отчёт за `2026-12-19` и более позднее значение `loaded_at_utc`. Для проверки этого прогона используются метки `move_app_device_metrics_daily` и `done` в `adb.log`.

Следующая проверка ADB от 21 декабря подтвердила продвижение `report_date` до `2026-12-19`. Время записи снимка — `2026-12-20 23:39:02` UTC (`2026-12-21 02:39:02` МСК). Для подтверждения штатного времени запуска используется журнал cron.
