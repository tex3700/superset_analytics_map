# Chart: Заказы приложения по дням

---
type: chart
name: "Заказы приложения по дням"
superset_chart_id: 142
dataset: marketing_order_attribution_daily_v1
dashboards:
  - rawmid-zakazy-registratsii-i-tseli-prilozheniya
---

Показывает два дневных ряда без дополнительной разбивки. В запросе чарта `SUM(app_orders_count)` даёт число заказов приложения, `SUM(orders_count)` — все подходящие заказы. Дата — `report_date`. Фиксированный фильтр — `fact_type = 'order_breakdown'`.

[Датасет](../datasets/marketing_order_attribution_daily_v1.md) · [Дашборд № 17](../dashboards/rawmid-zakazy-registratsii-i-tseli-prilozheniya.md) · [Открыть чарт в Superset](http://81.200.152.123:8088/explore/?slice_id=142)
