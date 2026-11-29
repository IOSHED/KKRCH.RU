<a id="get-pixels-connections"></a>

### <span style="background:#7CB342;padding:5px">GET</span> `/pixels/{scope_id:int}/connections`

|                | Описание                                                                 |
|----------------|--------------------------------------------------------------------------|
| **Назначение** | Список счётчиков scope для настроек и выбора в продвинутых настройках ссылки |
| **Auth**       | Bearer или X-Api-Key. Грант `pixels:read` / `pixels:*` / `*`             |
| **Логика**     | 1. Только подключения этого scope                                        |
|                | 2. Сортировка по `name`, затем `id`                                      |
|                | 3. Секрет GA4 не отдаётся, только `secret_set`                           |
|                | 4. `limit` — `max_pixel_connections` тарифа billing owner                 |
|                | 5. `max_pixels_per_short` — допустимое число счётчиков на ссылку         |
| **Параметры**  | `scope_id:int` — scope                                                   |
| **Кеш**        | `Cache-Control: private, no-store`                                       |

---

| Ответ | Код | Описание |
|-------|-----|----------|
| | 200 | Список, в том числе пустой |
| auth_error | 401 | Не авторизован |
| permission_denied_error | 403 | Нет `pixels:read` |
| api_key_scope_mismatch_error | 403 | Ключ другого scope |
| scope_not_found | 404 | Нет scope или доступа |
| server_error | 500 | Внутренняя ошибка |

---

<details open>
<summary><b>Пример ответа</b></summary>

```json
{
  "limit": 15,
  "max_pixels_per_short": 5,
  "connections": [
    {
      "id": 15,
      "provider": "yandex_metrika",
      "name": "Основной счётчик",
      "public_id": "12345678",
      "secret_set": false,
      "cabinet_url": "https://metrika.yandex.ru/dashboard?id=12345678",
      "created_at": "2026-11-26T12:00:00Z",
      "updated_at": "2026-11-26T12:00:00Z"
    }
  ]
}
```

</details>
