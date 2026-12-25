# Dataset: club_members_daily

---
type: dataset
name: club_members_daily
superset_dataset_id: 62
superset_type: physical
database: ADB
database_id: 4
schema: adb
physical_table: adb.club_members_daily
depends_on:
  - adb.club_members_daily
used_by_charts:
  - club-members-daily
---

Одна строка соответствует календарному дню замера UTC в [ADB](../tables/club_members_daily.md). Временная колонка — `report_date_utc`. Показатели общего числа и действующих участников относятся к одному замеру.

| Показатель | SQL при шаге Day |
|---|---|
| Все участники Клуба | `MAX(club_members_total)` |
| Действующие участники Клуба | `MAX(club_active_members)` |

Датасет подключён к [чарту № 169](../charts/club-members-daily.md) на [дашборде № 19](../dashboards/rawmid-app-club-advisors-feed.md). Первая строка ADB — за 24 декабря 2026 года UTC. Применение фильтра **«Период (UTC)»** подтверждено.
