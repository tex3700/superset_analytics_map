# Chart: Завершённые регистрации по источникам

---
type: chart
name: "Завершённые регистрации по источникам"
superset_chart_id: 149
dataset: customer_registration_daily_v1
dashboards:
  - rawmid-zakazy-registratsii-i-tseli-prilozheniya
---

Дневной график завершённых регистраций. В датасете `metric_date` описывает день `registered_at`, `registration_source` — источник, `SUM(registrations_count)` суммирует группы методов и платформ. В отчёт входят клиенты с заполненным `registered_at`.

[Датасет](../datasets/customer_registration_daily_v1.md) · [Дашборд № 17](../dashboards/rawmid-zakazy-registratsii-i-tseli-prilozheniya.md) · [Открыть чарт в Superset](http://81.200.152.123:8088/explore/?slice_id=149)
