# Chart: Действующие участники Клуба

---
type: chart
name: "Действующие участники Клуба"
superset_chart_id: 161
dataset: rawmid_app_daily_snapshot_v1
dashboards:
  - rawmid-app-club-advisors-feed
---

Линейный график. Дневная гранулярность по `report_date` (UTC). Диапазон задаёт фильтр **«Период (UTC)»** на панели.

Метрика `max_club_active_members` показывает размер Клуба среди действующих аккаунтов на момент замера. В MID учитываются записи `isclub = 1 AND status = 1`.

[Датасет № 60](../datasets/rawmid_app_daily_snapshot_v1.md) · [Дашборд № 19](../dashboards/rawmid-app-club-advisors-feed.md) · [Открыть чарт в Superset](http://81.200.152.123:8088/explore/?slice_id=161)
