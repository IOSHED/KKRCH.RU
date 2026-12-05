<a id="delete-subdomains"></a>

### <span style="background:#EF5350;padding:5px">DELETE</span> `/subdomains/{subdomain:str}`

|                      | Описание                                                                                           |
|----------------------|----------------------------------------------------------------------------------------------------|
| **Назначение**       | Мягко удаляет subdomain и деактивирует его ссылки                                                  |
| **Auth**             | Bearer или X-Api-Key                                                                               |
| **Логика**           | 1. При `scope_id` проверяет право `subdomains:delete` и принадлежность поддомена проекту. Без проекта Bearer может удалить поддомен из собственных проектов. |
|                      | 2. Устанавливает `subdomains.deleted_at = now()` (soft-delete, физически запись остаётся)          |
|                      | 3. Деактивирует все ссылки поддомена: `is_active = false`, `inactive_reason = 'subdomain_deleted'` |
|                      | &nbsp;&nbsp;&nbsp;Ссылки, уже деактивированные пользователем вручную, не перезаписываются          |
|                      | 4. Инвалидирует Redis-кеш availability и resolve для данного поддомена                             |
|                      | Поддомен можно восстановить через `POST /subdomains` с тем же именем                               |
| **Параметры**        | `subdomain:str` — имя поддомена. `scope_id:int?` — проект поддомена в query. |
| **Инвалидация кеша** | Очистка `shorts:availability:{subdomain}:*` и `short:resolve:{subdomain}:*`                        |

---

| Ответ        | Код | Описание                  |
|--------------|-----|---------------------------|
| success      | 204 | Subdomain удален          |
| auth_error   | 401 | Не авторизован            |
| company_owner_not_payed_error | 402 | Подписка владельца корпоративного проекта не оплачена |
| permission_denied_error       | 403 | Нет доступа к проекту или права удаления |
| api_key_other_scope           | 403 | API key привязан к другому проекту |
| subdomain_not_found           | 404 | Поддомен не найден |
| server_error | 500 | Внутренняя ошибка сервера |

---
