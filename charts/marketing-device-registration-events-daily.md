# Chart: События регистрации техники по дням

---
type: chart
name: "События регистрации техники по дням"
superset_chart_id: 150
dataset: device_registration_event_daily_v1
dashboards:
  - rawmid-zakazy-registratsii-i-tseli-prilozheniya
---

Дневной график журнала событий регистрации техники. В датасете дата — `report_date`, источник — `source_label`, количество — `SUM(events_count)`. Гостевые события входят в количество.

[Датасет](../datasets/device_registration_event_daily_v1.md) · [Дашборд № 17](../dashboards/rawmid-zakazy-registratsii-i-tseli-prilozheniya.md) · [Открыть чарт в Superset](http://81.200.152.123:8088/explore/?slice_id=150)
