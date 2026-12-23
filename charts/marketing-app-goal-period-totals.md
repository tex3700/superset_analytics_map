# Chart: Достижения целей за выбранный период

---
type: chart
name: "Достижения целей за выбранный период"
superset_chart_id: 151
dataset: metrika_goal_daily_v1
dashboards:
  - rawmid-zakazy-registratsii-i-tseli-prilozheniya
---

Таблица применяет фильтр панели **Time range** к `report_date` до группировки по `goal_name`. Для каждой цели отображается `SUM(reaches)` за выбранные даты. Строка **Summary** отключена, поскольку цели могут срабатывать совместно.

[Датасет](../datasets/metrika_goal_daily_v1.md) · [Дашборд № 17](../dashboards/rawmid-zakazy-registratsii-i-tseli-prilozheniya.md) · [Открыть чарт в Superset](http://81.200.152.123:8088/explore/?slice_id=151)
