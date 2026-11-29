<a id="patch-pixels-connections-connection_id"></a>

### <span style="background:#FFA726;padding:5px">PATCH</span> `/pixels/{scope_id:int}/connections/{connection_id:int}`

|                | Описание                                                                 |
|----------------|--------------------------------------------------------------------------|
| **Назначение** | Меняет имя, публичный id или секрет GA4                                  |
| **Auth**       | Bearer или X-Api-Key. Грант `pixels:write` / `pixels:*` / `*`            |
| **Логика**     | 1. Подключение принадлежит scope, иначе 404                              |
|                | 2. Поля необязательные. Пустое тело — 400 `pixel_patch_empty_error`             |
|                | 3. Опущенный `secret` не затирает сохранённый. Строка заменяет секрет    |
|                | 4. Смена `public_id` пересчитывает `cabinet_url`                         |
|                | 5. Уникальность имени и `(provider, public_id)` — как у create           |
| **Параметры**  | `scope_id:int`, `connection_id:int`                                      |
| **Инвалидация кеша** | `short:resolve:*` всех ссылок scope, где висит это подключение    |

Провайдер сменить нельзя.

---

| Ответ | Код | Описание |
|-------|-----|----------|
| | 200 | Обновлено |
| pixel_numeric_id_validation_error | 400 | Введите номер счётчика от 1 до 20 цифр. |
| pixel_audience_id_validation_error | 400 | Введите ID пикселя Яндекс Аудиторий от 1 до 32 цифр. |
| pixel_vk_id_validation_error | 400 | Введите ID пикселя VK до 64 символов. Допустимы латинские буквы, цифры, дефис и подчёркивание. |
| pixel_ga4_id_validation_error | 400 | Введите Measurement ID GA4 длиной от 4 до 32 символов. После G- допустимы латинские буквы и цифры. |
| pixel_name_empty_error | 400 | Введите название счётчика. |
| pixel_name_validation_error | 400 | Введите название счётчика длиной не более 80 символов. |
| pixel_name_characters_error | 400 | Уберите переносы строк и управляющие символы из названия. |
| pixel_secret_empty_error | 400 | Секрет API GA4 не может быть пустым. |
| pixel_secret_validation_error | 400 | Введите секрет API GA4 длиной не более 256 символов. |
| pixel_secret_unsupported_error | 400 | Уберите секрет API. Для этой платформы он не нужен. |
| pixel_patch_empty_error | 400 | Укажите новое название, ID счётчика или секрет API. |
| auth_error | 401 | Не авторизован |
| permission_denied_error | 403 | Нет `pixels:write` |
| api_key_scope_mismatch_error | 403 | Ключ другого scope |
| scope_not_found | 404 | Нет scope или доступа |
| pixel_connection_not_found_error | 404 | Нет подключения в этом scope |
| pixel_name_conflict_error | 409 | Название уже используется в проекте |
| pixel_connection_conflict_error | 409 | Такой `public_id` этого провайдера уже есть |
| server_error | 500 | Внутренняя ошибка |

---

<details open>
<summary><b>Пример запроса</b></summary>

```json
{
  "name": "Магазин, лето"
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
    "name": "Магазин, лето",
    "public_id": "12345678",
    "secret_set": false,
    "cabinet_url": "https://metrika.yandex.ru/dashboard?id=12345678",
    "created_at": "2026-11-26T12:00:00Z",
    "updated_at": "2026-11-26T12:10:00Z"
  }
}
```

</details>
