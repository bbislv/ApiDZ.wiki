# REST API (OpenAPI / Swagger)

[Файл](https://github.com/bbislv/ApiDZ/blob/master/wiki/openapi.yaml)
---

## Обзор эндпоинтов

| Метод | Путь | Описание | Тег |
|-------|------|----------|-----|
| GET | `/recommendation/{userId}` | Рекомендации по `user_id` | Recommendations |
| GET | `/rule` | Список динамических правил | Rules |
| POST | `/rule` | Создание правила | Rules |
| DELETE | `/rule/{productId}` | Удаление правила | Rules |
| GET | `/rule/stats` | Статистика срабатываний | Rules |
| POST | `/management/clear-caches` | Сброс Caffeine-кешей | Management |
| GET | `/management/info` | Имя и версия сервиса | Management |

---

## Примеры запросов

### Рекомендации

```http
GET /recommendation/2 HTTP/1.1
Host: localhost:8080
```

```json
[
  "Откройте накопительный счёт - вы активно пользуетесь дебетом, но ещё не используете накопительные продукты.",
  "Оформите «Простой кредит» - вы активно пользуетесь дебетом и не используете кредитные продукты."
]
```

### Создание правила

```http
POST /rule HTTP/1.1
Host: localhost:8080
Content-Type: application/json

{
  "product_name": "Простой кредит",
  "product_id": "ab138afb-f3ba-4a93-b74f-0fcee86d447f",
  "product_text": "Текст рекомендации для клиента",
  "rule": [
    {
      "query": "USER_OF",
      "arguments": ["CREDIT"],
      "negate": true
    },
    {
      "query": "TRANSACTION_SUM_COMPARE_DEPOSIT_WITHDRAW",
      "arguments": ["DEBIT", ">"],
      "negate": false
    },
    {
      "query": "TRANSACTION_SUM_COMPARE",
      "arguments": ["DEBIT", "DEPOSIT", ">", "100000"],
      "negate": false
    }
  ]
}
```




