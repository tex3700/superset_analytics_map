# Chart: Созданные записи клиентов по дням

---
type: chart
name: "Созданные записи клиентов по дням"
superset_chart_id: 145
dataset: customer_record_created_daily_v1
dashboards:
  - rawmid-zakazy-registratsii-i-tseli-prilozheniya
---

Дневной график созданных записей по источникам из `customer.registered`. В датасете дата — `report_date`, источник — `source_label`, дневное количество — `SUM(customer_records_count)`. Технические записи без завершённой регистрации входят в этот показатель.

[Датасет](../datasets/customer_record_created_daily_v1.md) · [Дашборд № 17](../dashboards/rawmid-zakazy-registratsii-i-tseli-prilozheniya.md) · [Открыть чарт в Superset](http://81.200.152.123:8088/explore/?slice_id=145)
