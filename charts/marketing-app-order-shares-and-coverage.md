# Chart: Доли приложения и полнота атрибуции

---
type: chart
name: "Доли приложения и полнота атрибуции"
superset_chart_id: 143
dataset: marketing_order_attribution_daily_v1
dashboards:
  - rawmid-zakazy-registratsii-i-tseli-prilozheniya
---

Группирует строки `fact_type = 'order_breakdown'` по дню `report_date`. Доля приложения среди всех заказов — `SUM(app_orders_count) / SUM(orders_count)`, среди заказов с известным каналом — `SUM(app_orders_count) / SUM(known_orders_count)`. Полнота атрибуции — `SUM(known_orders_count) / SUM(orders_count)`. SQL возвращает `NULL` при нулевом знаменателе.

[Датасет](../datasets/marketing_order_attribution_daily_v1.md) · [Дашборд № 17](../dashboards/rawmid-zakazy-registratsii-i-tseli-prilozheniya.md) · [Открыть чарт в Superset](http://81.200.152.123:8088/explore/?slice_id=143)
