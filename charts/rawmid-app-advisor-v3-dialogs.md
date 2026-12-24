# Chart: Уникальные диалоги советников V3 по дням

---
type: chart
name: "Уникальные диалоги советников V3 по дням"
superset_chart_id: 163
dataset: rawmid_app_daily_snapshot_v1
dashboards:
  - rawmid-app-club-advisors-feed
---

Столбчатый график. Дневная гранулярность по `report_date` (UTC). Диапазон задаёт фильтр **«Период (UTC)»** на панели.

Метрика `max_advisor_v3_dialogs_day` показывает за каждый день число уникальных `(customer_id, advisor_id, thread_id)` с завершённым ходом V3. Уникальность считается отдельно в пределах каждого дня.

[Датасет № 60](../datasets/rawmid_app_daily_snapshot_v1.md) · [Дашборд № 19](../dashboards/rawmid-app-club-advisors-feed.md) · [Открыть чарт в Superset](http://81.200.152.123:8088/explore/?slice_id=163)
