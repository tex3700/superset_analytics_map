# Chart: Источники трафика YouTube по дням

---
type: chart
name: "Источники трафика YouTube по дням"
superset_chart_id: 153
dataset: youtube_traffic_daily_v1
dashboards:
  - youtube-rawmid
---

**Time-series Bar Chart** на [дашборде № 18](../dashboards/youtube-rawmid.md). По оси даты `report_date` показаны дневные просмотры `SUM(views)` с группировкой по `traffic_source`. На него действует фильтр **Период YouTube (PT)**.

[Датасет № 57](../datasets/youtube_traffic_daily_v1.md) · [Открыть чарт в Superset](http://81.200.152.123:8088/explore/?slice_id=153)
