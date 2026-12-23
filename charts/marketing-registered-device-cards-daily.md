# Chart: Карточки техники по дням

---
type: chart
name: "Карточки техники по дням"
superset_chart_id: 146
dataset: customer_sernum_card_daily_v1
dashboards:
  - rawmid-zakazy-registratsii-i-tseli-prilozheniya
---

Дневной график карточек техники, созданных покупателями в MID. В датасете дата — `report_date`, источник — `source_label`, количество — `SUM(cards_count)`. Снимок карточек и журнал событий описаны отдельными показателями.

[Датасет](../datasets/customer_sernum_card_daily_v1.md) · [Дашборд № 17](../dashboards/rawmid-zakazy-registratsii-i-tseli-prilozheniya.md) · [Открыть чарт в Superset](http://81.200.152.123:8088/explore/?slice_id=146)
