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
| `yandex_metrika` | номер счётчика, только цифры | `tag.js`, `ym(id, "init")` на адресе короткой ссылки | `https://metrika.yandex.ru/dashboard?id={public_id}` |
| `yandex_audience` | номер пикселя Аудиторий, только цифры | `GET https://mc.yandex.ru/pixel/{public_id}?rnd={случайное}` | `https://audience.yandex.ru/` |
| `vk_ads` | id пикселя VK Рекламы | пиксельный URL VK Рекламы с этим id | страница пикселя в кабинете VK Рекламы |
| `top_mail_ru` | id счётчика Топ Mail.Ru, только цифры | `GET https://top-fwz1.mail.ru/counter?id={public_id}` | `https://top.mail.ru/visits?id={public_id}` |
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
2. Если на ссылке есть Метрика, Аудитории, VK или Топ Mail.Ru, браузер получает
   короткую HTML-страницу по адресу короткой ссылки. Метрика ставится
   официальным `tag.js` (`ym(id, "init")`); переход — когда счётчик готов, не
   дольше 0,8 с. Аудитории, VK и Топ Mail.Ru уходят `fetch keepalive` и переход
   их не ждёт. stats-reader эти провайдеры не вызывает.
3. Writer записывает клик и агрегаты как сейчас.
4. Если `is_bot = true` или у ссылки нет подключений — серверный хит не шлётся
   (`result=skipped`).
5. GA4 stats-reader шлёт сам (Measurement Protocol). Ошибка не откатывает клик.

Пока resolve-кеш ссылки не инвалидирован, хит идёт по подключениям из
снимка, с которым резолвилась ссылка. Create/patch/delete подключения и
смена `pixel_connection_ids` сбрасывают `short:resolve:*` затронутых ссылок.

---

## Привязка к ссылке

Поле create / patch / bulk short: `pixel_connection_ids: int[]`.

- Пустой массив или поле опущено на create — счётчиков нет.
- На patch поле опущено — привязка не меняется. `[]` снимает все.
- Каждый id принадлежит этому scope. Иначе 400
  `pixel_connection_not_found_error`.
- Не больше **5** id на ссылку. Иначе 400 `pixel_bindings_limit_error`.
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
