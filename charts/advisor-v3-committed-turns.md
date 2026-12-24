# Chart: Завершённые ходы V3

---
type: chart
name: "Завершённые ходы V3"
superset_chart_id: 167
dataset: advisor_v3_daily
dashboards:
  - rawmid-app-club-advisors-feed
---

Дневные столбцы по советникам. Ось — `report_date_utc`, шаг **Day**, разбивка — `advisor_id`, метрика — `SUM(committed_turns)`. Применение фильтра **«Период (UTC)»** проверяется после первого наполнения таблицы.

[Датасет № 61](../datasets/advisor_v3_daily.md) · [Дашборд № 19](../dashboards/rawmid-app-club-advisors-feed.md) · [Открыть чарт](http://81.200.152.123:8088/explore/?slice_id=167)
