# Dataset: rawmid_app_daily_snapshot_v1

---
type: dataset
name: rawmid_app_daily_snapshot_v1
superset_dataset_id: 60
superset_type: virtual
database: ADB
database_id: 4
schema: adb
depends_on:
  - adb.rawmid_app_daily_snapshot
used_by_charts:
  - rawmid-app-snapshot-overview
  - rawmid-app-active-keys
  - rawmid-app-active-customers
  - rawmid-app-club-active-members
  - rawmid-app-chef-recipe-builds
  - rawmid-app-advisor-v3-dialogs
  - rawmid-app-feed-cumulative
  - rawmid-app-feed-counter-changes
  - rawmid-app-feed-opens-by-type
---

Одна строка соответствует снимку за день UTC. Временная колонка — `report_date`. Ключи, активные аккаунты, Клуб, сборки Шефа, дневные диалоги V3 и показатели ленты берутся из [среза ADB](../tables/rawmid_app_daily_snapshot.md). Данные по устройствам доступны в отдельном [датасете № 50](app_device_metrics_daily.md).

`feed_views_change` и `feed_clicks_change` рассчитываются между снимками соседних календарных дней. При пропуске дня результат остаётся `NULL`. Снижение накопительного счётчика сохраняется как отрицательная разница. Дневные открытия по типам и тестовые открытия поступают готовыми полями из ADB.

Датасет используется в [таблице № 156](../charts/rawmid-app-snapshot-overview.md) и графиках № 159–166 на [дашборде № 19](../dashboards/rawmid-app-club-advisors-feed.md).

## Метрики Superset

| Техническое имя | Подпись в Superset | SQL |
|---|---|---|
| `max_active_keys_day` | Ключи за день | `MAX(active_keys_day)` |
| `max_active_keys_30d` | Ключи за 30 суток | `MAX(active_keys_30d)` |
| `max_active_customers_day` | Аккаунты за день | `MAX(active_customers_day)` |
| `max_active_customers_30d` | Аккаунты за 30 дней | `MAX(active_customers_30d)` |
| `max_club_active_members` | Участники клуба за день | `MAX(club_active_members)` |
| `sum_recipe_builds_day` | Сборки Шефа за день | `SUM(recipe_builds_day)` |
| `max_advisor_v3_dialogs_day` | Диалоги советников за день | `MAX(advisor_v3_dialogs_day)` |
| `max_feed_views_total` | Открытия накопительно | `MAX(feed_views_total)` |
| `max_feed_clicks_total` | Клики накопительно | `MAX(feed_clicks_total)` |
| `sum_feed_views_change` | Изменение отображения ленты | `SUM(feed_views_change)` |
| `sum_feed_clicks_change` | Изменение количества кликов в ленте | `SUM(feed_clicks_change)` |
| `sum_feed_open_post_day` | Посты | `SUM(feed_open_post_day)` |
| `sum_feed_open_article_day` | Статьи | `SUM(feed_open_article_day)` |
| `sum_feed_open_promo_day` | Промо | `SUM(feed_open_promo_day)` |
| `sum_feed_open_recipe_day` | Рецепты | `SUM(feed_open_recipe_day)` |
| `sum_feed_open_survey_day` | Опросы | `SUM(feed_open_survey_day)` |

## SQL

```sql
WITH snapshots AS (
    SELECT
        snapshot_date,
        captured_at_msk,
        active_keys_day,
        active_keys_30d,
        club_active_members,
        recipe_builds_day,
        advisor_v3_dialogs_day,
        feed_views_total,
        feed_clicks_total,
        active_customers_day,
        active_customers_30d,
        feed_open_post_day,
        feed_open_article_day,
        feed_open_promo_day,
        feed_open_recipe_day,
        feed_open_survey_day,
        feed_open_test_day,
        LAG(snapshot_date) OVER (ORDER BY snapshot_date) AS previous_snapshot_date,
        LAG(feed_views_total) OVER (ORDER BY snapshot_date) AS previous_feed_views_total,
        LAG(feed_clicks_total) OVER (ORDER BY snapshot_date) AS previous_feed_clicks_total
    FROM adb.rawmid_app_daily_snapshot
)
SELECT
    snapshot_date AS report_date,
    captured_at_msk,
    active_keys_day,
    active_keys_30d,
    club_active_members,
    recipe_builds_day,
    advisor_v3_dialogs_day,
    feed_views_total,
    feed_clicks_total,
    active_customers_day,
    active_customers_30d,
    feed_open_post_day,
    feed_open_article_day,
    feed_open_promo_day,
    feed_open_recipe_day,
    feed_open_survey_day,
    feed_open_test_day,
    CASE WHEN DATEDIFF(snapshot_date, previous_snapshot_date) = 1 THEN
        CAST(feed_views_total AS DECIMAL(20, 0)) - CAST(previous_feed_views_total AS DECIMAL(20, 0))
    END AS feed_views_change,
    CASE WHEN DATEDIFF(snapshot_date, previous_snapshot_date) = 1 THEN
        CAST(feed_clicks_total AS DECIMAL(20, 0)) - CAST(previous_feed_clicks_total AS DECIMAL(20, 0))
    END AS feed_clicks_change
FROM snapshots
```
