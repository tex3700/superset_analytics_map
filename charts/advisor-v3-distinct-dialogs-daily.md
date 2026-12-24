# Chart: Уникальные диалоги V3 за день

---
type: chart
name: "Уникальные диалоги V3 за день"
superset_chart_id: 168
dataset: advisor_v3_daily
dashboards:
  - rawmid-app-club-advisors-feed
---

Дневные столбцы по советникам. Ось — `report_date_utc`, шаг **Day**, разбивка — `advisor_id`, метрика — `SUM(distinct_dialogs)`. Применение фильтра **«Период (UTC)»** проверяется после первого наполнения таблицы.

Диалог может встречаться в нескольких днях. Показатель отражает уникальность внутри дня и советника.

[Датасет № 61](../datasets/advisor_v3_daily.md) · [Дашборд № 19](../dashboards/rawmid-app-club-advisors-feed.md) · [Открыть чарт](http://81.200.152.123:8088/explore/?slice_id=168)
