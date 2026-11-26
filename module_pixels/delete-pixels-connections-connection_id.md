<a id="delete-pixels-connections-connection_id"></a>

### <span style="background:#EF5350;padding:5px">DELETE</span> `/pixels/{scope_id:int}/connections/{connection_id:int}`

|                | Описание                                                                 |
|----------------|--------------------------------------------------------------------------|
| **Назначение** | Удаляет счётчик и снимает его со всех ссылок scope                       |
| **Auth**       | Bearer или X-Api-Key. Грант `pixels:write` / `pixels:*` / `*`            |
| **Логика**     | 1. Подключение принадлежит scope, иначе 404                              |
|                | 2. Удаляет строку и связи `pixel_connection_ids`                         |
|                | 3. Короткие ссылки не удаляет                                            |
| **Параметры**  | `scope_id:int`, `connection_id:int`                                      |
| **Инвалидация кеша** | `short:resolve:*` ссылок, с которых снят счётчик                   |

Ответ без тела.

---

| Ответ | Код | Описание |
|-------|-----|----------|
| | 204 | Удалено |
| auth_error | 401 | Не авторизован |
| permission_denied_error | 403 | Нет `pixels:write` |
| api_key_scope_mismatch_error | 403 | Ключ другого scope |
| scope_not_found | 404 | Нет scope или доступа |
| pixel_connection_not_found_error | 404 | Нет подключения в этом scope |
| server_error | 500 | Внутренняя ошибка |
