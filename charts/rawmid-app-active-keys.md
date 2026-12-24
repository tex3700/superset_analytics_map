# Chart: Активные ключи приложения

---
type: chart
name: "Активные ключи приложения"
superset_chart_id: 159
dataset: rawmid_app_daily_snapshot_v1
dashboards:
  - rawmid-app-club-advisors-feed
---

Линейный график. Дневная гранулярность по `report_date` (UTC). Диапазон задаёт фильтр **«Период (UTC)»** на панели.

Метрики `max_active_keys_day` и `max_active_keys_30d` показывают число ключей с активностью за день UTC и за скользящие 30 суток к моменту замера.

[Датасет № 60](../datasets/rawmid_app_daily_snapshot_v1.md) · [Дашборд № 19](../dashboards/rawmid-app-club-advisors-feed.md) · [Открыть чарт в Superset](http://81.200.152.123:8088/explore/?slice_id=159)
