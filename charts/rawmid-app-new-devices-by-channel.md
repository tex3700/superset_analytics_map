# Chart: Впервые замеченные устройства по каналам

---
type: chart
name: "Впервые замеченные устройства по каналам"
superset_chart_id: 158
dataset: app_device_metrics_daily
dashboards:
  - rawmid-app-club-advisors-feed
---

Столбчатый график. Дневная гранулярность по `report_date` (UTC). Диапазон задаёт фильтр **«Период (UTC)»** на панели.

Метрика `new_devices` (`SUM(new_devices)`). Разбивка по `distribution_channel` даёт одну серию на канал. Строка `all` содержит общий итог и исключается из разбивки.

В чарте действует фильтр `distribution_channel <> 'all'`. `unknown` входит в разбивку при наличии данных. После удаления ограничения на единственный канал подтверждено, что чарт показывает данные.

[Датасет № 50](../datasets/app_device_metrics_daily.md) · [Дашборд № 19](../dashboards/rawmid-app-club-advisors-feed.md) · [Открыть чарт в Superset](http://81.200.152.123:8088/explore/?slice_id=158)
