# Dashboard: YouTube — @rawmid

---
type: dashboard
name: YouTube — @rawmid
superset_dashboard_id: 18
---

Панель собрана из четырёх чартов канала RAWMID, перенесённых с дашборда № 17. [Открыть дашборд № 18](http://81.200.152.123:8088/superset/dashboard/18/)

| № | Чарт | Датасет |
|---:|---|---|
| 152 | [Просмотры и время просмотра YouTube по дням, мин](../charts/youtube-channel-daily.md) | [№ 56](../datasets/youtube_channel_daily_v1.md) |
| 153 | [Источники трафика YouTube по дням](../charts/youtube-traffic-daily.md) | [№ 57](../datasets/youtube_traffic_daily_v1.md) |
| 154 | [Просмотры YouTube по странам](../charts/youtube-country-period.md) | [№ 58](../datasets/youtube_country_period_v1.md) |
| 155 | [Топ роликов YouTube по просмотрам](../charts/youtube-top-videos-period.md) | [№ 59](../datasets/youtube_top_videos_period_v1.md) |

Фильтр **«Период YouTube (PT)»** типа **Time range** применяется к чартам № 152 и 153 по полю `report_date` в календаре `America/Los_Angeles`. Таблицы № 154 и 155 показывают последний доступный интервал каждого отчёта. Границы периода видны в поле `report_period`.

Контроль за 1–7 декабря 2026 года дал 36 865 просмотров и 30 835 минут в общем отчёте. Дневной фильтр проверялся на диапазоне с 1 декабря до 8 декабря с исключающей конечной датой. [Загрузка YouTube → ADB](../ingestion/rawmid-youtube-analytics-daily.md)
