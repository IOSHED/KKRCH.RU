<a id="delete-custom-domains"></a>

### <span style="background:#EF5350;padding:5px">DELETE</span> `/custom-domains`

|                      | Описание                                                                                                                |
|----------------------|-------------------------------------------------------------------------------------------------------------------------|
| **Назначение**       | Мягко удаляет собственный домен и деактивирует ссылки на нём                                                            |
| **Auth**             | Bearer или X-Api-Key                                                                                                    |
| **Логика**           | 1. При `scope_id` проверяет право `custom_domains:delete` и принадлежность домена проекту. Без проекта Bearer может удалить домен из собственных проектов. |
|                      | 2. `deleted_at = now()`, `status = deleted`                                                                             |
|                      | 3. Деактивирует все shorts с `custom_domain = domain`: `is_active = false`, `inactive_reason = 'custom_domain_deleted'` |
|                      | &nbsp;&nbsp;&nbsp;Ссылки, уже деактивированные вручную, **не** перезаписываются                                         |
|                      | 4. Инвалидирует resolve/availability кеш для домена                                                                     |
|                      | 5. Домен можно снова зарегистрировать через `POST /custom-domains` (новый `verification_token`)                         |
| **Параметры**        | `domain:str` — FQDN в body. `scope_id:int?` — проект домена в body. |
| **Инвалидация кеша** | После записи очищаются resolve и availability для домена. |

---

| Ответ                        | Код | Описание                         |
|------------------------------|-----|----------------------------------|
| success                      | 204 | Домен удалён                     |
| auth_error                   | 401 | Не авторизован                   |
| company_owner_not_payed_error | 402 | Подписка владельца корпоративного проекта не оплачена |
| permission_denied_error      | 403 | Нет права удаления |
| scope_forbidden_error        | 403 | Проект недоступен |
| api_key_other_scope          | 403 | API key привязан к другому проекту |
| domain_not_found             | 404 | Домен не найден |
| server_error                 | 500 | Внутренняя ошибка сервера        |

---

<details open>
<summary><b>Пример запроса</b></summary>

```json
{
  "domain": "go.company.ru",
  "scope_id": 42
}
```

</details>
