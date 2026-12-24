# Chart: Открытия ленты по типам материалов

---
type: chart
name: "Открытия ленты по типам материалов"
superset_chart_id: 166
dataset: rawmid_app_daily_snapshot_v1
dashboards:
  - rawmid-app-club-advisors-feed
---

Столбчатый график. Дневная гранулярность по `report_date` (UTC). Диапазон задаёт фильтр **«Период (UTC)»** на панели.

Метрики `sum_feed_open_post_day`, `sum_feed_open_article_day`, `sum_feed_open_promo_day`, `sum_feed_open_recipe_day` и `sum_feed_open_survey_day` показывают пять дневных рядов. Тестовые открытия доступны в [таблице № 156](rawmid-app-snapshot-overview.md).

[Датасет № 60](../datasets/rawmid_app_daily_snapshot_v1.md) · [Дашборд № 19](../dashboards/rawmid-app-club-advisors-feed.md) · [Открыть чарт в Superset](http://81.200.152.123:8088/explore/?slice_id=166)
