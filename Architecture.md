# Архитектура ApiDZ

## Диаграмма компонентов

```mermaid
flowchart TB
    subgraph external [Внешние системы]
        TG[Telegram API]
        MON[Мониторинг / оркестратор]
        MGR[Менеджер / Postman]
    end

    subgraph apidz [ApiDZ Spring Boot]
        BOT[RecommendationBot]
        RC[RecommendationController]
        RULE[RuleController]
        MGMT[ManagementController]

        RS[RecommendationService]
        SRS[StaticRecommendationService]
        RES[RuleEvaluationService]
        UKS[UserKnowledgeService]
        RTS[RuleTriggerStatService]
        CMS[CacheManagementService]

        subgraph cache [Caffeine]
            C1[userProductCache]
            C2[transactionSumCache]
            C3[depositWithdrawCompareCache]
        end
    end

    subgraph data [Данные]
        KB[(База знаний\nusers, user_transactions)]
        RULES[(PostgreSQL rules_db\nrules, rule_trigger_stats)]
    end

    TG <-->|long polling| BOT
    MGR --> RULE
    MGR --> RC
    MON --> MGMT

    BOT --> RS
    RC --> RS
    RULE --> RTS
    MGMT --> CMS

    RS --> SRS
    RS --> RES
    RS --> RTS
    RES --> UKS
    SRS --> UKS
    UKS --> cache
    UKS --> KB
    RS --> RULES
    RULE --> RULES
    RTS --> RULES
    CMS --> cache
```

### Внешние вызовы к приложению

- REST: клиенты, менеджер, интеграции
- Telegram: пользователи через бота `@bbislv`
- Management: внешняя система мониторинга

### Вызовы наружу

- **Telegram Bot API** — отправка сообщений, long polling
- **Базы данных** — JDBC к H2/PostgreSQL (БЗ) и PostgreSQL (правила)

---

## Диаграмма деятельности: выдача рекомендаций

```mermaid
flowchart TD
    Start([Запрос рекомендаций\nREST или Telegram]) --> Resolve{Telegram?}
    Resolve -->|Да| FindUser[Поиск user по username]
    FindUser --> Found{Ровно 1 пользователь?}
    Found -->|Нет| NotFound[Ответ: Пользователь не найден]
    Found -->|Да| UserId[user_id из БД]
    Resolve -->|Нет| UserId

    UserId --> Static[StaticRecommendationService:\nпроверка статических правил]
    Static --> StaticOut[Добавить тексты статических рекомендаций]

    StaticOut --> LoadRules[Загрузить все правила из PostgreSQL]
    LoadRules --> Loop{Ещё есть правила?}
    Loop -->|Да| Eval[RuleEvaluationService:\nAND всех query в rule JSON]
    Eval --> Match{Правило выполнено?}
    Match -->|Да| Inc[Увеличить счётчик stats]
    Inc --> AddDyn[Добавить product_text]
    Match -->|Нет| Loop
    AddDyn --> Loop
    Loop -->|Нет| Return([Вернуть список рекомендаций])
```

---

## Слои приложения

| Слой | Пакет | Назначение |
|------|-------|------------|
| Controller / Bot | `controller`, `bot` | HTTP и Telegram |
| Service | `service` | Бизнес-логика, правила, кеш |
| Repository | `repository` | JPA-доступ к двум БД |
| Domain | `domain.main`, `domain.rules` | Сущности |
| Config | `config` | DataSource, JPA, Cache, Telegram |
