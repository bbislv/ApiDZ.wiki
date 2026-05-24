# Развёртывание ApiDZ

## Необходимые сервисы

| Сервис | Назначение | Примечание |
|--------|------------|------------|
| **PostgreSQL** | БД динамических правил | База `rules_db`, пользователь с правами DDL/DML |
| **База знаний** | Пользователи и транзакции | H2 (dev) или PostgreSQL (prod) |
| **Telegram Bot API** | Бот | Токен от @BotFather |
| **JRE 21** | Runtime | |

### Создание PostgreSQL для правил

```sql
CREATE DATABASE rules_db;
```

Liquibase создаст таблицы `rules` и `rule_trigger_stats` при первом запуске.

---

## Сборка JAR

```bash
./mvnw package
```

Артефакт: `target/ApiDZ-0.0.1-SNAPSHOT.jar`

Goal `build-info` записывает версию из `pom.xml` в `META-INF/build-info.properties` для `/management/info`.

---

## Запуск

### Локально

```bash
export TELEGRAM_BOT_TOKEN=<токен_бота>
export SPRING_DATASOURCE_RULES_PASSWORD=<пароль_postgres>

java -jar target/ApiDZ-0.0.1-SNAPSHOT.jar
```

Или через Maven:

```bash
./mvnw spring-boot:run
```

Приложение: http://localhost:8080  
H2 Console (dev): http://localhost:8080/h2-console  
JDBC URL: `jdbc:h2:mem:maindb`, user: `sa`, password: пустой

---

## Переменные окружения

Spring Boot преобразует `application.properties` в ENV (точка → подчёркивание, UPPER_CASE):

| Свойство | Переменная окружения | Описание |
|----------|---------------------|----------|
| `spring.application.name` | `SPRING_APPLICATION_NAME` | Имя приложения |
| `spring.datasource.url` | `SPRING_DATASOURCE_URL` | JDBC URL базы знаний |
| `spring.datasource.username` | `SPRING_DATASOURCE_USERNAME` | Пользователь БЗ |
| `spring.datasource.password` | `SPRING_DATASOURCE_PASSWORD` | Пароль БЗ |
| `spring.datasource.driver-class-name` | `SPRING_DATASOURCE_DRIVER_CLASS_NAME` | JDBC-драйвер БЗ |
| `spring.datasource-rules.url` | `SPRING_DATASOURCE_RULES_URL` | JDBC URL правил |
| `spring.datasource-rules.username` | `SPRING_DATASOURCE_RULES_USERNAME` | Пользователь rules DB |
| `spring.datasource-rules.password` | `SPRING_DATASOURCE_RULES_PASSWORD` | Пароль rules DB |
| `spring.datasource-rules.driver-class-name` | `SPRING_DATASOURCE_RULES_DRIVER_CLASS_NAME` | JDBC-драйвер rules |
| `telegram.bot.username` | `TELEGRAM_BOT_USERNAME` | Username бота |
| `telegram.bot.token` | `TELEGRAM_BOT_TOKEN` | **Обязательно** для работы бота |
| `management.service.name` | `MANAGEMENT_SERVICE_NAME` | Имя в `/management/info` |
| `cache.caffeine.spec` | `CACHE_CAFFEINE_SPEC` | Спецификация Caffeine |

---

## Проверка после деплоя

```bash
curl http://localhost:8080/management/info
curl http://localhost:8080/recommendation/2
curl http://localhost:8080/rule/stats
```

Telegram: `/recommend maria`

---

## Тестовые данные (dev)

| username | user_id | Ожидание |
|----------|---------|----------|
| `ivan` | 1 | Нет |
| `maria` | 2 | «Простой кредит» |
