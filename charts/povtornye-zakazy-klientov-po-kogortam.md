# Chart: Повторные заказы клиентов по когортам

---
type: chart
name: Повторные заказы клиентов по когортам
superset_chart_id: 133
dataset: device_customer_repeat_orders_v1
dashboards: []
---

## Назначение

Таблица для просмотра результата [датасета повторных заказов](../datasets/device_customer_repeat_orders_v1.md). Одному `shop_order_id` могут соответствовать строки разных типов `fact_type` и валют. Для проверки конкретного заказа используйте `cohort_type`, `shop_order_id`, `fact_type` и `currency`.

## Superset

- Chart ID — `133`.
- Тип — `Table`.
- Dataset ID — `47`.
- Фильтры чарта отсутствуют по переданной конфигурации.
- Размещение на дашборде и сохранённый набор колонок не указаны.

[Открыть чарт в Superset](http://81.200.152.123:8088/explore/?slice_id=133)
