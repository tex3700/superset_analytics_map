# ADB Table: youtube_video_dictionary

---
type: adb_table
name: youtube_video_dictionary
schema: adb
database: ADB
updated_by:
  - n8n:rawmid_youtube_analytics_daily
source_tables:
  - youtube_data_api:videos.list
used_by_datasets:
  - youtube_top_videos_period_v1
---

Одна строка соответствует ролику `video_id` канала RAWMID. Из `videos.list` сохраняются `video_title` и `published_at_utc`. `loaded_at_utc` показывает время обновления записи. Workflow обновляет названия роликов текущего топа и удаляет из справочника записи старше 30 дней. В факте сохраняются ID и показатели ролика.

[Загрузка](../ingestion/rawmid-youtube-analytics-daily.md) · [Датасет топа](../datasets/youtube_top_videos_period_v1.md)
