# Pixels Module

Именованные счётчики внешних платформ на scope и отправка хита после клика.
Цифры лидов и конверсий модуль **не** забирает и **не** показывает: их смотрят
в кабинете платформы по `cabinet_url`.

Метрика, Аудитории, VK и Топ Mail.Ru грузятся браузером на редиректе: так уходят его cookie,
User-Agent и IP. GA4 шлёт [stats-reader](../stats_reader.md) из `stats:queue`.
Отдельной очереди и своего раздела статистики нет.

OAuth нет. Яндекс Метрике, пикселю VK Рекламы и Топ Mail.Ru достаточно
публичного id. У Google Analytics 4 серверный хит просит API secret из админки
GA4 (пароль, не OAuth).

---

## Оглавление

| Иконка | Раздел                         | Ссылка                                              |
|--------|--------------------------------|-----------------------------------------------------|
| 🎯     | Use cases                      | [ссылка](#use-cases)                                |
| 🔌     | Провайдеры                     | [ссылка](#провайдеры)                               |
| 🗄️    | Что храним                     | [ссылка](#что-храним)                               |
| 📡     | Хит из stats-reader            | [ссылка](#хит-из-stats-reader)                      |
| 🔗     | Привязка к ссылке              | [ссылка](#привязка-к-ссылке)                        |
| 🔒     | Доступ и лимиты                | [ссылка](#доступ-и-лимиты)                          |
| 📈     | Метрики Prometheus             | [ссылка](#метрики-prometheus)                       |
| 📋     | Сводная таблица эндпоинтов     | [ссылка](#сводная-таблица-эндпоинтов)               |
| ↳      | POST /pixels/{scope}/connections | [ссылка](module_pixels/post-pixels-connections.md) |
| ↳      | GET /pixels/{scope}/connections  | [ссылка](module_pixels/get-pixels-connections.md)  |
| ↳      | PATCH /pixels/{scope}/connections/{id} | [ссылка](module_pixels/patch-pixels-connections-connection_id.md) |
| ↳      | DELETE /pixels/{scope}/connections/{id} | [ссылка](module_pixels/delete-pixels-connections-connection_id.md) |

---

## Use cases

| Сценарий | Что делает пользователь | Что делает API |
|----------|-------------------------|----------------|
| Подключить Метрику в настройках scope | Вставляет номер счётчика и имя | `POST /pixels/{scope}/connections` |
| Несколько счётчиков одной платформы | Разные имена, разные id | Несколько строк одного `provider` |
| Повесить счётчик на ссылку | Продвинутые настройки, выбор из списка scope | `pixel_connection_ids` в create/patch short |
| Открыть цифры | Ссылка «счётчик» на карточке ссылки | `cabinet_url` в объекте подключения |
| Клик по короткой ссылке | Ничего | stats-reader шлёт watch-хит, если ссылка не бот |

Подсказки «где скопировать id» рисует фронт.

---

## Провайдеры

Список закрытый. Новый провайдер — значение enum на бэкенде. Неизвестный
`provider` в `POST /pixels/{scope}/connections` — 400
`pixel_provider_validation_error`.

| `provider` | Что вводит пользователь | Хит | `cabinet_url` |
|------------|-------------------------|-----|---------------|
| `yandex_metrika` | номер счётчика, только цифры | `tag.js`, просмотр `ym(id, "hit", …)` | `https://metrika.yandex.ru/dashboard?id={public_id}` |
| `yandex_audience` | номер пикселя Аудиторий, только цифры | `GET https://mc.yandex.ru/pixel/{public_id}?rnd={случайное}` | `https://audience.yandex.ru/` |
| `vk_ads` | id пикселя VK Рекламы | `code.js` для числовых ID, `vk.com/rtrg` для прежних ID | страница пикселя в кабинете VK Рекламы |
| `top_mail_ru` | id счётчика Топ Mail.Ru, только цифры | `code.js`, событие `pageView` | `https://top.mail.ru/visits?id={public_id}` |
| `google_analytics_4` | Measurement ID (`G-…`) и API secret | Measurement Protocol GA4 | `https://analytics.google.com/analytics/web/` |

`page-url` хита — публичный URL короткой ссылки (схема, хост, path), не
destination. Визит в Метрике — переход по короткой ссылке и не дублирует
счётчик, который уже стоит на лендинге. `utm_*` и макросы Директа / Ads
модуль не дописывает и не затирает. Query-параметр `kk_sid` на destination
не добавляется.

У `google_analytics_4` без `secret` подключение сохранить нельзя: хит
Measurement Protocol без secret не уходит. Секрет в GET/PATCH-ответе не
возвращается, только `secret_set: true`. В логах секрет редактируется.
Остальным провайдерам поле `secret` не передают.

---

## Что храним

Только конфигурация. Суточных целей, лидов, конверсий и кэша ответов
платформы нет.

| Сущность | Поля |
|----------|------|
| `pixel_connections` | `scope_id`, `provider`, `name`, `public_id`, опционально секрет GA4, `created_at`, `updated_at` |
| привязка к short | `pixel_connection_ids` на ссылке |

Пара `(scope_id, provider, public_id)` уникальна. `name` — 1..80 символов,
уникален в scope без учёта регистра. Удаление подключения снимает его со
всех ссылок scope. Сами ссылки не удаляются.

Секрет GA4 хранится так, чтобы ответ API и лог его не содержали.

---

## Хит из stats-reader

1. Успешный редирект публикует обычный `ClickEvent` в `stats:queue`.
2. При навигации по ссылке с браузерными пикселями HTML запускает все
   привязанные счётчики. Метрика использует `tag.js` и отдельный `hit` с
   URL и реферером для каждого ID. Числовые пиксели VK Рекламы и Топ Mail.Ru
   используют `code.js` и `pageView`. Аудитории и прежние ID VK отправляются
   через `fetch` с `keepalive` и `credentials: "include"`.
3. Переход происходит после завершения отправки или по таймауту. Верхняя
   граница ожидания составляет 1,5 с для счётчиков с SDK и 0,8 с для остальных.
   Браузер применяет собственные правила доступа к сторонним cookie.
4. Writer записывает клик и агрегаты как сейчас.
5. Если `is_bot = true` или у ссылки нет подключений — серверный хит не шлётся
   (`result=skipped`).
6. GA4 stats-reader отправляет через Measurement Protocol. При повторном
   переходе на том же хосте GA4 использует идентификаторы посетителя и сессии
   из cookie браузера. Сессия истекает через 30 минут без переходов по
   ссылкам с GA4. Ошибка отправки не откатывает клик.

Конфигурация пикселей читается из актуальных привязок ссылки в Postgres.

---

## Привязка к ссылке

Поле create / patch / bulk short: `pixel_connection_ids: int[]`.

- Пустой массив или поле опущено на create — счётчиков нет.
- На patch поле опущено — привязка не меняется. `[]` снимает все.
- Каждый id принадлежит этому scope. Иначе 400
  `pixel_connection_not_found_error`.
- При превышении `max_pixels_per_short` возвращается 400 `pixel_bindings_limit_error`. Лимит отдаёт список подключений.
- Дубликаты в массиве схлопываются.

В ответе short поле `pixels`: массив
`{ id, name, provider, public_id, cabinet_url }` в порядке id.
Секрета там нет.

Привязка к папке отсутствует. Папка в UI ничего не агрегирует по пикселям.

---

## Доступ и лимиты

Лимит числа подключений — `max_pixel_connections` тарифа **billing owner**
scope (личный owner или owner компании). Матрица —
[subscription_politics.md](../../business/subscription_politics.md).

| Грант | Ручки |
|-------|-------|
| `pixels:read` / `pixels:*` / `*` | `GET …/connections` |
| `pixels:write` / `pixels:*` / `*` | POST / PATCH / DELETE подключений |
| `shorts:write` | запись `pixel_connection_ids` |

Owner scope проходит без гранта. Участник и API key — по словарю
[module_api_keys](module_api_keys.md#permissions-общий-словарь-с-collaboration).

Сверх лимита подключений scope — 402 `pixel_connections_limit_error`.
На FREE и FREE_PLUS лимит 0: создать подключение нельзя, уже привязанные
после даунгрейда остаются на ссылке, новые create/patch с непустым
`pixel_connection_ids` получают тот же 402.

---

## Метрики Prometheus

Счётчики пишет stats-reader через методы рядом с `record_stats_reader_*` в
`services/backend/src/services/src/services/impls/infra/prometheus_service.rs`.
Текст — на порту метрик stats-reader.

| Метрика | Тип | Лейблы | Когда |
|---------|-----|--------|-------|
| `stats_reader_pixel_dispatch_total` | Counter | `provider`, `result` | `ok` — HTTP платформы успешен; `error` — сеть или не-2xx; `skipped` — бот или нет подключений |
| `stats_reader_pixel_dispatch_seconds` | Histogram | `provider` | Длительность HTTP хита. Для `skipped` не пишется |

`skipped` инкрементируется один раз на событие, не на каждого провайдера.
`ok` / `error` — один раз на каждое подключение.

---

## Сводная таблица эндпоинтов

| Метод | Путь | Авторизация | Описание |
|-------|------|-------------|----------|
| `POST` | `/pixels/{scope_id}/connections` | 🔒 Bearer \| X-Api-Key | Создать подключение |
| `GET` | `/pixels/{scope_id}/connections` | 🔒 Bearer \| X-Api-Key | Список подключений scope |
| `PATCH` | `/pixels/{scope_id}/connections/{connection_id}` | 🔒 Bearer \| X-Api-Key | Имя, id, секрет GA4 |
| `DELETE` | `/pixels/{scope_id}/connections/{connection_id}` | 🔒 Bearer \| X-Api-Key | Удалить и снять со ссылок |

Ошибки, общие для ручек scope:

| Kind | Код | Когда |
|------|-----|-------|
| `auth_error` | 401 | Нет сессии и нет ключа |
| `permission_denied_error` | 403 | Нет гранта |
| `api_key_scope_mismatch_error` | 403 | Ключ другого scope |
| `scope_not_found` | 404 | Scope нет или нет доступа |
| `server_error` | 500 | Внутренняя ошибка |
