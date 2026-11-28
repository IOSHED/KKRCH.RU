<a id="post-pixels-connections"></a>

### <span style="background:#42A5F5;padding:5px">POST</span> `/pixels/{scope_id:int}/connections`

|                      | Описание                                                                    |
|----------------------|-----------------------------------------------------------------------------|
| **Назначение**       | Подключает счётчик к scope. Несколько штук одного провайдера разрешены      |
| **Auth**             | Bearer или X-Api-Key. Грант `pixels:write` / `pixels:*` / `*`               |
| **Логика**           | 1. `provider` из списка модуля, иначе 400 `pixel_provider_validation_error` |
|                      | 2. `name` 1..80, уникален в scope без регистра                              |
|                      | 3. `public_id`: цифры у Метрики и Топ Mail.Ru; `G-` у GA4; непустой id у VK |
|                      | 4. GA4 требует `secret` 1..256. Остальным провайдерам `secret` нельзя       |
|                      | 5. Пара `(provider, public_id)` уникальна в scope                           |
|                      | 6. Число подключений scope `< max_pixel_connections` billing owner          |
| **Параметры**        | `scope_id:int` — scope                                                      |
| **Инвалидация кеша** | Нет, пока подключение не привязано к ссылке                                 |

Контракт провайдеров — [module_pixels.md](../module_pixels.md#провайдеры).

---

| Ответ                           | Код | Описание                                            |
|---------------------------------|-----|-----------------------------------------------------|
|                                 | 201 | Подключение создано                                 |
| pixel_provider_validation_error | 400 | Неизвестный provider или форма `public_id`          |
| pixel_name_validation_error     | 400 | Пустое имя, длиннее 80 или имя уже есть             |
| pixel_secret_validation_error   | 400 | GA4 без secret, либо secret у провайдера без secret |
| pixel_connections_limit_error   | 402 | Лимит тарифа billing owner                          |
| auth_error                      | 401 | Не авторизован                                      |
| permission_denied_error         | 403 | Нет `pixels:write`                                  |
| api_key_scope_mismatch_error    | 403 | Ключ другого scope                                  |
| scope_not_found                 | 404 | Нет scope или доступа                               |
| pixel_connection_conflict_error | 409 | Такой `public_id` этого провайдера уже есть         |
| server_error                    | 500 | Внутренняя ошибка                                   |

---

<details open>
<summary><b>Пример запроса</b></summary>

```json
{
  "provider": "yandex_metrika",
  "name": "Основной счётчик",
  "public_id": "12345678"
}
```

</details>

<details open>
<summary><b>Пример ответа</b></summary>

```json
{
  "connection": {
    "id": 15,
    "provider": "yandex_metrika",
    "name": "Основной счётчик",
    "public_id": "12345678",
    "secret_set": false,
    "cabinet_url": "https://metrika.yandex.ru/dashboard?id=12345678",
    "created_at": "2026-11-26T12:00:00Z",
    "updated_at": "2026-11-26T12:00:00Z"
  }
}
```

</details>
