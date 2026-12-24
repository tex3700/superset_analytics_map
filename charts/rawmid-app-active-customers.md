# Chart: Активные аккаунты приложения

---
type: chart
name: "Активные аккаунты приложения"
superset_chart_id: 160
dataset: rawmid_app_daily_snapshot_v1
dashboards:
  - rawmid-app-club-advisors-feed
---

Линейный график. Дневная гранулярность по `report_date` (UTC). Диапазон задаёт фильтр **«Период (UTC)»** на панели.

Метрики `max_active_customers_day` и `max_active_customers_30d` показывают число активных аккаунтов за день UTC и за 30 календарных дней UTC. Тестовые аккаунты исключаются в источнике.

[Датасет № 60](../datasets/rawmid_app_daily_snapshot_v1.md) · [Дашборд № 19](../dashboards/rawmid-app-club-advisors-feed.md) · [Открыть чарт в Superset](http://81.200.152.123:8088/explore/?slice_id=160)
