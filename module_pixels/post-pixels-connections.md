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
| pixel_provider_validation_error | 400 | Выберите поддерживаемую платформу счётчика. |
| pixel_numeric_id_validation_error | 400 | Введите номер счётчика от 1 до 20 цифр. |
| pixel_audience_id_validation_error | 400 | Введите ID пикселя Яндекс Аудиторий от 1 до 32 цифр. |
| pixel_vk_id_validation_error | 400 | Введите ID пикселя VK до 64 символов. Допустимы латинские буквы, цифры, дефис и подчёркивание. |
| pixel_ga4_id_validation_error | 400 | Введите Measurement ID GA4 длиной от 4 до 32 символов. После G- допустимы латинские буквы и цифры. |
| pixel_name_empty_error | 400 | Введите название счётчика. |
| pixel_name_validation_error | 400 | Введите название счётчика длиной не более 80 символов. |
| pixel_name_characters_error | 400 | Уберите переносы строк и управляющие символы из названия. |
| pixel_secret_required_error | 400 | Введите секрет API из настроек потока данных GA4. |
| pixel_secret_empty_error | 400 | Секрет API GA4 не может быть пустым. |
| pixel_secret_validation_error | 400 | Введите секрет API GA4 длиной не более 256 символов. |
| pixel_secret_unsupported_error | 400 | Уберите секрет API. Для этой платформы он не нужен. |
| pixel_connections_limit_error   | 402 | Лимит тарифа billing owner                          |
| auth_error                      | 401 | Не авторизован                                      |
| permission_denied_error         | 403 | Нет `pixels:write`                                  |
| api_key_scope_mismatch_error    | 403 | Ключ другого scope                                  |
| scope_not_found                 | 404 | Нет scope или доступа                               |
| pixel_name_conflict_error | 409 | Название уже используется в проекте |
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
