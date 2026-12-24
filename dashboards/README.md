# Dashboards

## Описанные dashboards

| Dashboard ID | Dashboard | Назначение |
|---:|---|---|
| `16` | [Качество данных аналитики](./kachestvo-dannyh-analitiki.md) | Контроль качества attribution и полноты данных за rolling window 90 дней |
| `17` | [RAWMID — заказы, регистрации и цели приложения](./rawmid-zakazy-registratsii-i-tseli-prilozheniya.md) | 15 чартов по MID и Яндекс Метрике. |
| `18` | [YouTube — @rawmid](./youtube-rawmid.md) | Четыре чарта YouTube и фильтр отчётных дат по тихоокеанскому календарю. |
| `19` | [RAWMID — приложение, Клуб, советники и лента](./rawmid-app-club-advisors-feed.md) | Таблица дневного среза, 13 графиков и фильтр «Период (UTC)». |

В этой папке описываем дашборды Superset.

Для каждого дашборда фиксируем:

- назначение дашборда;
- аудиторию;
- список чартов;
- ключевые фильтры;
- основные датасеты;
- бизнес-логику интерпретации показателей.

Для нового дашборда используйте шаблон:

[../templates/dashboard-template.md](../templates/dashboard-template.md)
