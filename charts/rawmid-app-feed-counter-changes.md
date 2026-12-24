# Chart: Изменение счётчиков ленты между замерами

---
type: chart
name: "Изменение счётчиков ленты между замерами"
superset_chart_id: 165
dataset: rawmid_app_daily_snapshot_v1
dashboards:
  - rawmid-app-club-advisors-feed
---

Столбчатый график. Дневная гранулярность по `report_date` (UTC). Диапазон задаёт фильтр **«Период (UTC)»** на панели.

Метрики `sum_feed_views_change` и `sum_feed_clicks_change` показывают изменение накопительных счётчиков между соседними календарными днями UTC. Знак сохраняется. При пропуске соседнего снимка разница остаётся пустой.

[Датасет № 60](../datasets/rawmid_app_daily_snapshot_v1.md) · [Дашборд № 19](../dashboards/rawmid-app-club-advisors-feed.md) · [Открыть чарт в Superset](http://81.200.152.123:8088/explore/?slice_id=165)
