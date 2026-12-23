# Source: YouTube Analytics — RAWMID

---
type: source
name: youtube_analytics
source_type: api
channel_id: UCvXXHCfiKRFooyrLKb1-U4w
handle: '@rawmid'
---

`reports.query` возвращает `views` и `estimatedMinutesWatched` для авторизованного канала. Идентификатор канала подтверждён двумя запросами YouTube Data API через handle и `mine=true`. `videos.list` возвращает названия и даты публикации роликов. [Отчёты YouTube Analytics](https://developers.google.com/youtube/analytics/reference/reports/query) · [Метаданные роликов](https://developers.google.com/youtube/data/reference/rest/v3/videos/list)

Динамика канала использует измерение `day`, дневной трафик — `day,insightTrafficSourceType`. Страны `country` и топ `video` запрашиваются за интервал, обе даты включены. Отчётный день задаёт тихоокеанский часовой пояс `America/Los_Angeles`. Ответ может заканчиваться раньше запрошенной даты, если часть метрик за последние дни ещё недоступна. [Измерения и отчётные даты](https://developers.google.com/youtube/analytics/dimensions#time-periods)

Данные загружает [workflow YouTube Analytics → ADB](../ingestion/rawmid-youtube-analytics-daily.md).
