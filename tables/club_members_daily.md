# ADB Table: club_members_daily

---
type: adb_table
name: club_members_daily
schema: adb
grain: день замера UTC
updated_by:
  - adb_cron_php:move_club_members_daily
used_by_datasets:
  - club_members_daily
---

Первичный ключ — `report_date_utc`. `captured_at_utc` — время замера в MID. В одном запросе к `madeindream.customer` считаются `club_members_total` по `isclub = 1` и `club_active_members` по `isclub = 1 AND status = 1`. При повторном запуске за те же сутки сохраняется более свежий замер.

История начинается 24 декабря 2026 года UTC. Первый замер в ADB в 23:38:58 UTC показал 4 320 участников, из них 4 319 действующих. Контрольный запрос в MID в 18:01:32 UTC дал те же значения. Проверка даты замера и соотношения счётчиков не вернула нарушений. [Загрузка CRM](../ingestion/adb-cron-php.md#загрузка-численности-клуба)
