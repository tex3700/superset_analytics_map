# Ingestion: RAWMID — YouTube Analytics → ADB

---
type: ingestion
name: rawmid_youtube_analytics_daily
tool: n8n
workflow_id: CF3HXMqSx6PGAApk
schedule: daily 04:45 America/Los_Angeles
source: youtube_analytics
writes_to:
  - adb.youtube_analytics_fact
  - adb.youtube_video_dictionary
  - adb.marketing_analytics_load_run
---

Рабочий workflow опубликован в аккаунте Алексея. Для прогонов он использует доступ к [каналу RAWMID](../sources/youtube-analytics.md) и проверяет его ID `UCvXXHCfiKRFooyrLKb1-U4w`. [Открыть workflow в n8n](https://n8n.madeindream.com/workflow/CF3HXMqSx6PGAApk)

Штатный запуск обновляет 14 отчётных дней по дату «сегодня минус три дня» включительно. Дни считаются по `America/Los_Angeles`. Workflow получает общий дневной отчёт и дневные источники трафика, страны и топ роликов за доступный интервал. Метаданные видео загружаются пакетами до 50 ID.

`adb.store_youtube_analytics_v1` записывает факты и результат запуска внутри транзакции. Повторный запуск обновляет затронутые дни или точные границы интервального отчёта. Некорректный или пустой ответ сохраняет ранее записанные строки. В журнале `adb.marketing_analytics_load_run` для YouTube используется `source_system = 'youtube_analytics'`, `source_key` равен ID канала. Часы загрузки фиксируются в UTC.

## Контроль

Первый плановый запуск `#633286` в n8n завершился со статусом **Succeeded** 24 декабря 2026 года. В интерфейсе показано время 15:45:45 и длительность 8,173 с. Журнал ADB подтвердил период 8–21 декабря по тихоокеанскому времени и пять записей `run_id` 21–25 со статусом `success` и пустым `error_code`. Граница `data_through` по всем отчётам — 21 декабря. Время завершения — 12:45:53 UTC. [Запуск в n8n](https://n8n.madeindream.com/workflow/CF3HXMqSx6PGAApk/executions/633286) · [Версия aa2910eb](https://n8n.madeindream.com/workflow/CF3HXMqSx6PGAApk/history/aa2910eb-8583-41ae-a074-86a8a5d041b1)

Контрольные SELECT для `channel_daily.run_id = 21` подтвердили все 14 дат со статусом `written` и временем загрузки 12:45:53 UTC. У всех пяти отчётов `rows_match = 1`. Суммы 14 дневных строк совпали с общим отчётом канала.

| Тип отчёта | Строки в ADB | Просмотры | Минуты просмотра |
|---|---:|---:|---:|
| `channel_daily` | 14 | 62 134 | 55 740 |
| `traffic_daily` | 172 | 62 131 | 55 666 |
| `country_period` | 23 | 52 609 | 44 673 |
| `top_video_period` | 200 | 56 015 | 49 644 |
| `video_metadata` | 200 | — | — |

Для общего итога канала используются показатели `channel_daily`. Источники трафика, страны и топ роликов показывают собственные разрезы API.

23 декабря 2026 года выполнены два ручных прогона за 1–7 декабря. Первый — `run_id` 10–14, повторный — 15–19. Во всех записях статус `success`. После повтора сохранились 318 фактов и 200 строк справочника. Сверка выполнена по ответам API и данным ADB. Доступ к YouTube Studio отсутствует.

| Тип отчёта | Строки | Просмотры | Минуты просмотра |
|---|---:|---:|---:|
| `channel_daily` | 7 | 36 865 | 30 835 |
| `traffic_daily` | 89 | 36 865 | 30 797 |
| `country_period` | 22 | 31 835 | 25 169 |
| `top_video_period` | 200 | 33 333 | 27 584 |

[Факты YouTube](../tables/youtube_analytics_fact.md) · [Справочник видео](../tables/youtube_video_dictionary.md) · [Дашборд № 18](../dashboards/youtube-rawmid.md)
