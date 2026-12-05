<a id="get-subdomains"></a>

### <span style="background:#7CB342;padding:5px">GET</span> `/subdomains`

|                | Описание                                                                                                                                             |
|----------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Назначение** | Возвращает список subdomains                                                                                                                         |
| **Auth**       | Bearer или X-Api-Key                                                                                                                                 |
| **Логика**     | 1. Возвращает subdomains, чей `scope_id` принадлежит пользователю (JOIN со `scopes`) — фильтрация по `owner_type` / `company_id` идёт по полям scope |
| **Параметры**  | `owner_type:str?` - `personal` или `company`, `company_id:int?` - фильтр компании                                                                    |
| **Параметр проекта** | `scope_id:int?` — список конкретного проекта. Проверяется право `subdomains:read` и привязка ключа к проекту. |
| **Кеш**        | Список читается из Postgres. Ответ содержит `Cache-Control: private, no-store`. |

Без проекта Bearer возвращает поддомены собственных личных проектов и компаний.
API key всегда ограничен своим проектом. `can_create` и `can_delete` отражают
права на операции. При праве создания поля `used` и `limit` содержат количество
активных поддоменов владельца по всем его проектам и лимит его тарифа.
Записи с `deleted_at` отображаются для восстановления. Они не расходуют лимит.

---

| Ответ                        | Код | Описание                         |
|------------------------------|-----|----------------------------------|
| success                      | 200 | Список subdomains                |
| auth_error                   | 401 | Не авторизован                   |
| company_owner_not_payed_error | 402 | Подписка владельца корпоративного проекта не оплачена |
| permission_denied_error      | 403 | Нет доступа к проекту или права чтения |
| api_key_other_scope          | 403 | API key привязан к другому проекту |
| server_error                 | 500 | Внутренняя ошибка сервера        |

---

<details open>
<summary><b>Пример ответа</b></summary>

```json
{
  "subdomains": [
    {
      "name": "my-short-link",
      "scope_id": 41,
      "deleted_at": null,
      "owner": {
        "type": "personal"
      }
    },
    {
      "name": "brand-short-link",
      "scope_id": 42,
      "deleted_at": "2024-06-01T12:00:00Z",
      "owner": {
        "type": "company",
        "company_id": 1001
      }
    }
  ],
  "can_create": true,
  "can_delete": true,
  "used": 1,
  "limit": 3
}
```

</details>
