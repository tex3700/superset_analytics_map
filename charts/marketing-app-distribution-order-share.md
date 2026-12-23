# Chart: Вклад каналов дистрибуции в заказы

---
type: chart
name: "Вклад каналов дистрибуции в заказы"
superset_chart_id: 148
dataset: marketing_order_attribution_daily_v1
dashboards:
  - rawmid-zakazy-registratsii-i-tseli-prilozheniya
---

Группирует `fact_type = 'app_distribution_contribution'` по дню `report_date` и паре `app_platform`, `distribution_channel`. Для каждой серии рассчитывает `SUM(app_orders_count) / NULLIF(SUM(orders_denominator), 0)`. Знаменатель охватывает все подходящие заказы выбранных витрин.

[Датасет](../datasets/marketing_order_attribution_daily_v1.md) · [Дашборд № 17](../dashboards/rawmid-zakazy-registratsii-i-tseli-prilozheniya.md) · [Открыть чарт в Superset](http://81.200.152.123:8088/explore/?slice_id=148)
