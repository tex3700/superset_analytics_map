# Chart: Заказы по каналам, витринам и дням

---
type: chart
name: "Заказы по каналам, витринам и дням"
superset_chart_id: 138
dataset: marketing_order_attribution_daily_v1
dashboards:
  - rawmid-zakazy-registratsii-i-tseli-prilozheniya
---

Табличное представление [датасета](../datasets/marketing_order_attribution_daily_v1.md) без дополнительного агрегирования. В проверенных строках `fact_type = 'order_breakdown'`. Видны день, витрина, тип строки, канал, платформа, дистрибуция, количество всех заказов группы, заказов приложения и заказов с известным каналом. Отдельные типы строк используются в чартах вкладов.

[Открыть таблицу в Superset](http://81.200.152.123:8088/explore/?slice_id=138)
