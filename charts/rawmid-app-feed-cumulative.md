# Chart: Накопительные счётчики нативных постов

---
type: chart
name: "Накопительные счётчики нативных постов"
superset_chart_id: 164
dataset: rawmid_app_daily_snapshot_v1
dashboards:
  - rawmid-app-club-advisors-feed
---

Линейный график. Дневная гранулярность по `report_date` (UTC). Диапазон задаёт фильтр **«Период (UTC)»** на панели.

Метрики `max_feed_views_total` и `max_feed_clicks_total` показывают накопительные суммы открытий и кликов нативных постов на момент замера.

[Датасет № 60](../datasets/rawmid_app_daily_snapshot_v1.md) · [Дашборд № 19](../dashboards/rawmid-app-club-advisors-feed.md) · [Открыть чарт в Superset](http://81.200.152.123:8088/explore/?slice_id=164)
