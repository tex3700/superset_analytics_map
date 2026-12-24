# Chart: Просмотры и время просмотра YouTube по дням, мин

---
type: chart
name: "Просмотры и время просмотра YouTube по дням, мин"
superset_chart_id: 152
dataset: youtube_channel_daily_v1
dashboards:
  - youtube-rawmid
---

**Mixed chart** на [дашборде № 18](../dashboards/youtube-rawmid.md). Показывает две серии на одной оси даты `report_date` с дневной гранулярностью. Просмотры считаются как `SUM(views)`, время просмотра в минутах — как `SUM(estimated_minutes_watched)`. На него действует фильтр **Период YouTube (PT)**.

[Датасет № 56](../datasets/youtube_channel_daily_v1.md) · [Открыть чарт в Superset](http://81.200.152.123:8088/explore/?slice_id=152)
