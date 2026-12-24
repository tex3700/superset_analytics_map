# Chart: DAU и MAU устройств

---
type: chart
name: "DAU и MAU устройств"
superset_chart_id: 157
dataset: app_device_metrics_daily
dashboards:
  - rawmid-app-club-advisors-feed
---

Линейный график. Дневная гранулярность по `report_date` (UTC). Диапазон задаёт фильтр **«Период (UTC)»** на панели.

Метрики `dau_devices` (`MAX(dau_devices)`) и `mau_30_devices` (`MAX(mau_30_devices)`). Фиксированный фильтр `distribution_channel = 'all'` выбирает общий итог с дедупликацией устройств. Пустое значение MAU означает отсутствие полного окна данных.

[Датасет № 50](../datasets/app_device_metrics_daily.md) · [Дашборд № 19](../dashboards/rawmid-app-club-advisors-feed.md) · [Открыть чарт в Superset](http://81.200.152.123:8088/explore/?slice_id=157)
