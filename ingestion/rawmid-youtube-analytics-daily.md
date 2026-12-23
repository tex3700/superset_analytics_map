# Ingestion: RAWMID — YouTube Analytics → ADB

---
type: ingestion
name: rawmid_youtube_analytics_daily
tool: n8n
schedule: daily 04:45 America/Los_Angeles
source: youtube_analytics
writes_to:
  - adb.youtube_analytics_fact
  - adb.youtube_video_dictionary
  - adb.marketing_analytics_load_run
---

Рабочий workflow опубликован в аккаунте Алексея. Для прогонов он использует доступ к [каналу RAWMID](../sources/youtube-analytics.md) и проверяет его ID `UCvXXHCfiKRFooyrLKb1-U4w`. Выполнение первого запуска по расписанию ещё предстоит подтвердить по журналу ADB.

Штатный запуск обновляет 14 отчётных дней по дату «сегодня минус три дня» включительно. Дни считаются по `America/Los_Angeles`. Workflow получает общий дневной отчёт и дневные источники трафика, страны и топ роликов за доступный интервал. Метаданные видео загружаются пакетами до 50 ID.

`adb.store_youtube_analytics_v1` записывает факты и результат запуска внутри транзакции. Повторный запуск обновляет затронутые дни или точные границы интервального отчёта. Некорректный или пустой ответ сохраняет ранее записанные строки. В журнале `adb.marketing_analytics_load_run` для YouTube используется `source_system = 'youtube_analytics'`, `source_key` равен ID канала. Часы загрузки фиксируются в UTC.

## Контроль

23 декабря 2026 года выполнены два ручных прогона за 1–7 декабря. Первый — `run_id` 10–14, повторный — 15–19. Во всех записях статус `success`. После повтора сохранились 318 фактов и 200 строк справочника. Сверка выполнена по ответам API и данным ADB. Доступ к YouTube Studio отсутствует.

| Тип отчёта | Строки | Просмотры | Минуты просмотра |
|---|---:|---:|---:|
| `channel_daily` | 7 | 36 865 | 30 835 |
| `traffic_daily` | 89 | 36 865 | 30 797 |
| `country_period` | 22 | 31 835 | 25 169 |
| `top_video_period` | 200 | 33 333 | 27 584 |

[Факты YouTube](../tables/youtube_analytics_fact.md) · [Справочник видео](../tables/youtube_video_dictionary.md) · [Дашборд № 17](../dashboards/rawmid-zakazy-registratsii-i-tseli-prilozheniya.md)
