# ADB Table: rawmid_app_daily_snapshot

---
type: adb_table
name: rawmid_app_daily_snapshot
schema: adb
database: ADB
updated_by:
  - n8n:rawmid_app_daily_snapshot
used_by_datasets:
  - rawmid_app_daily_snapshot_v1
---

Одна строка на `snapshot_date` UTC, первичный ключ — `snapshot_date`. `captured_at_msk` хранит момент замера по Москве. Таблица содержит даты и агрегаты. [Процесс загрузки](../ingestion/rawmid-app-daily-snapshot.md)

| Поля | Что содержат |
|---|---|
| `active_keys_day`, `active_keys_30d` | Активные API-ключи за текущий день UTC и последние 30 суток. |
| `active_customers_day`, `active_customers_30d` | Уникальные вошедшие аккаунты за день и за 30 календарных дней UTC. |
| `club_active_members` | Действующие участники Клуба на момент замера. |
| `recipe_builds_day` | Успешные сборки конструктора Шефа по дню UTC. |
| `advisor_v3_dialogs_day` | Уникальные диалоги V3 с завершённым ходом за день UTC. |
| `feed_views_total`, `feed_clicks_total` | Накопительные суммы по нативным постам на момент замера. |
| `feed_open_post_day`, `feed_open_article_day`, `feed_open_promo_day`, `feed_open_recipe_day`, `feed_open_survey_day`, `feed_open_test_day` | Дневные открытия по типам и открытия тестовых аккаунтов. |

Колонки активных аккаунтов и дневных открытий допускают `NULL` для дат без сохранённого значения. В проверенном диапазоне с 2 по 23 декабря 2026 года присутствует 21 уникальный снимок. Пропущен 18 декабря. Изменение накопительного счётчика за день рассчитывается только между соседними датами.

Дневные срезы ключей ведутся отдельно от [DAU и MAU устройств](app_device_metrics_daily.md). Таблица среза подключена через [датасет № 60](../datasets/rawmid_app_daily_snapshot_v1.md) на [дашборде № 19](../dashboards/rawmid-app-club-advisors-feed.md).
