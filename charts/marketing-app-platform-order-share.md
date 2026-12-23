# Chart: Вклад платформ приложения в общее число заказов

---
type: chart
name: "Вклад платформ приложения в общее число заказов"
superset_chart_id: 144
dataset: marketing_order_attribution_daily_v1
dashboards:
  - rawmid-zakazy-registratsii-i-tseli-prilozheniya
---

Группирует `fact_type = 'app_platform_contribution'` по дню `report_date` и `app_platform`. Для каждой платформы показывает `SUM(app_orders_count) / NULLIF(SUM(orders_denominator), 0)`. Знаменатель охватывает все подходящие заказы выбранных витрин для каждой серии.

[Датасет](../datasets/marketing_order_attribution_daily_v1.md) · [Дашборд № 17](../dashboards/rawmid-zakazy-registratsii-i-tseli-prilozheniya.md) · [Открыть чарт в Superset](http://81.200.152.123:8088/explore/?slice_id=144)
