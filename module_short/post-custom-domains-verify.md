<a id="post-custom-domains-verify"></a>

### <span style="background:#42A5F5;padding:5px">POST</span> `/custom-domains/verify`

|                      | Описание                                                                                              |
|----------------------|-------------------------------------------------------------------------------------------------------|
| **Назначение**       | Проверяет DNS TXT (владение) и CNAME/A (маршрутизация) для зарегистрированного домена                 |
| **Auth**             | Bearer или X-Api-Key                                                                                  |
| **Логика**           | 1. При `scope_id` проверяет право `custom_domains:write` и принадлежность домена проекту. Без проекта Bearer проверяет домен из собственных проектов. |
|                      | 2. Rate limit: не чаще `custom_domains.verify_min_interval` на домен (default 30s) → 429              |
|                      | 3. Если `verification_expires_at` прошло → `410 verification_expired_error`; reissue через `POST /custom-domains` |
|                      | 4. **TXT check:** резолв `_urlshortener.{domain}` (или apex-правило из конфига), ищет `urlshortener-verify={token}` |
|                      | 5. TXT не найден → `status` остаётся `pending_verification`, `last_check_error` заполняется, **200** с `verified: false` |
|                      | 6. TXT найден → `verified_at = now()`, `status = verified`                                          |
|                      | 7. **Routing check:** CNAME-probe под wildcard `*.{зона}` → `custom_domains.routing_cname_target` |
|                      | 8. Routing ок → `status = active`, `routing_checked_at = now()`                                       |
|                      | 9. Routing не ок при успешном TXT → `status = verified`, в ответе `routing_ok: false` + подсказка   |
|                      | 10. Пишет `last_check_at`. |
| **Параметры**        | `domain:str` — FQDN в body. `scope_id:int?` — проект домена в body. |
| **Инвалидация кеша** | После записи очищаются resolve и availability для домена. |

> DNS lookup выполняется **синхронно** в handler'е с таймаутом
> `custom_domains.dns_lookup_timeout`. Сбой резолвера (timeout, SERVFAIL) →
> **не** меняет статус домена, `503 dns_resolver_unavailable_error` или
> `200` + `verified: false` + `last_check_error` (выбор за реализацией; в v1 —
> `200` с ошибкой в теле, чтобы UI мог показать «попробуйте позже»).
>
> **WARNING:** записи DNS часто вступают в силу не сразу (TTL / кеш резолверов).
> Отсутствие TXT/CNAME при первой проверке не значит, что записи неверны —
> UI должен подсказать подождать и повторить verify.

---

| Ответ                          | Код | Описание                                                       |
|--------------------------------|-----|----------------------------------------------------------------|
| success (verified)             | 200 | TXT (+ опционально routing) проверены, тело с `status`         |
| success (not yet)              | 200 | Проверка выполнена, верификация не пройдена (`verified: false`) |
| auth_error                     | 401 | Не авторизован                                                 |
| company_owner_not_payed_error  | 402 | Подписка владельца корпоративного проекта не оплачена |
| permission_denied_error        | 403 | Нет права записи |
| scope_forbidden_error          | 403 | Проект недоступен |
| api_key_other_scope            | 403 | API key привязан к другому проекту |
| domain_not_found               | 404 | Домен не найден |
| verification_expired_error     | 410 | Истёк срок `verification_token`; пересоздать через POST      |
| too_many_requests              | 429 | Слишком частые проверки                                        |
| server_error                   | 500 | Внутренняя ошибка сервера                                      |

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

<details open>
<summary><b>Пример ответа — TXT ок, CNAME ещё нет</b></summary>

```json
{
  "domain": "go.company.ru",
  "status": "verified",
  "verified": true,
  "routing_ok": false,
  "last_check_at": "2026-07-30T10:20:00Z",
  "last_check_error": "CNAME probe go.company.ru does not point to edge.kkoroch.ru (ожидается запись *.company.ru → edge.kkoroch.ru)",
  "dns_instructions": {
    "routing": {
      "type": "CNAME",
      "host": "*.company.ru",
      "value": "edge.kkoroch.ru"
    }
  }
}
```

</details>

<details open>
<summary><b>Пример ответа — полностью active</b></summary>

```json
{
  "domain": "go.company.ru",
  "status": "active",
  "verified": true,
  "routing_ok": true,
  "verified_at": "2026-07-30T10:15:00Z",
  "routing_checked_at": "2026-07-30T10:20:00Z",
  "last_check_at": "2026-07-30T10:20:00Z",
  "last_check_error": null
}
```

</details>

<details>
<summary><b>Схема</b></summary>

```mermaid
sequenceDiagram
    participant Client
    participant API as HTTP API
    participant DNS as Public DNS
    participant PG as Postgres
    Client ->> API: POST /custom-domains/verify { domain }
    API ->> PG: SELECT custom_domains
    API ->> DNS: TXT _urlshortener.{domain}
    alt TXT mismatch
        API ->> PG: UPDATE last_check_*
        API -->> Client: 200 verified=false
    else TXT ok
        API ->> DNS: CNAME/A {domain}
        alt routing ok
            API ->> PG: status=active
            API -->> Client: 200 status=active
        else routing pending
            API ->> PG: status=verified
            API -->> Client: 200 routing_ok=false
        end
    end
```

</details>
