<a id="patch-pixels-connections-connection_id"></a>

### <span style="background:#FFA726;padding:5px">PATCH</span> `/pixels/{scope_id:int}/connections/{connection_id:int}`

|                | Описание                                                                 |
|----------------|--------------------------------------------------------------------------|
| **Назначение** | Меняет имя, публичный id или секрет GA4                                  |
| **Auth**       | Bearer или X-Api-Key. Грант `pixels:write` / `pixels:*` / `*`            |
| **Логика**     | 1. Подключение принадлежит scope, иначе 404                              |
|                | 2. Поля необязательные. Пустое тело — 400 `validation_error`             |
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
| pixel_provider_validation_error | 400 | Форма `public_id` не подходит провайдеру |
| pixel_name_validation_error | 400 | Имя пустое, длиннее 80 или занято |
| pixel_secret_validation_error | 400 | Пустой secret или secret у провайдера без secret |
| validation_error | 400 | Пустое тело |
| auth_error | 401 | Не авторизован |
| permission_denied_error | 403 | Нет `pixels:write` |
| api_key_scope_mismatch_error | 403 | Ключ другого scope |
| scope_not_found | 404 | Нет scope или доступа |
| pixel_connection_not_found_error | 404 | Нет подключения в этом scope |
| pixel_connection_conflict_error | 409 | Имя или `public_id` уже заняты |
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
