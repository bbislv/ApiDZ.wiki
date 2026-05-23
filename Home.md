# ApiDZ - сервис рекомендаций

## Описание

**ApiDZ** - backend-сервис банка для персональных рекомендаций продуктов. Система анализирует транзакции клиентов из базы знаний, применяет статические и динамические правила и отдаёт результат через REST API и Telegram-бота.

## Стек технологий

| Категория | Технологии |
|-----------|------------|
| Язык / runtime | Java 21 |
| Framework | Spring Boot 4, Spring Web, Spring Data JPA |
| Базы данных | H2 или PostgreSQL (база знаний), PostgreSQL (правила) |
| Миграции | Liquibase |
| Кеш | Caffeine |
| Бот | telegrambots-spring-boot-starter 6.9 |
| Сборка | Maven |