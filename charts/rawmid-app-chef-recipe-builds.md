# Chart: Успешные сборки Шефа по дням

---
type: chart
name: "Успешные сборки Шефа по дням"
superset_chart_id: 162
dataset: rawmid_app_daily_snapshot_v1
dashboards:
  - rawmid-app-club-advisors-feed
---

Столбчатый график. Дневная гранулярность по `report_date` (UTC). Диапазон задаёт фильтр **«Период (UTC)»** на панели.

Метрика `sum_recipe_builds_day` показывает число успешных сборок Шефа за день UTC по `day_key` и `result IS NOT NULL` в MID.

[Датасет № 60](../datasets/rawmid_app_daily_snapshot_v1.md) · [Дашборд № 19](../dashboards/rawmid-app-club-advisors-feed.md) · [Открыть чарт в Superset](http://81.200.152.123:8088/explore/?slice_id=162)
