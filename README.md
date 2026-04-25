# 🛰️ Система управления спутниковыми группировками

## Общее описание

Система состоит из двух независимых микросервисов:

1. **Space Operation Center (Server)** — основной сервис управления спутниками
2. **Mission Scheduler (Client)** — сервис-планировщик для автоматического выполнения миссий

---

## 🚀 Запуск системы в контейнере

### 📋 Требования

- Установленный **Docker** (версия 20.10+)
- Установленный **Docker Compose** (версия 2.0+)
- Свободные порты: `8080` (Server), `8081` (Client)

---

## 📁 Структура проекта

```
project-root/
├── Server/
│   ├── src/
│   ├── build.gradle.kts
│   └── Dockerfile
├── Client/
│   ├── src/
│   ├── build.gradle.kts
│   └── Dockerfile
└── docker-compose.yml
```


### Файлы для запуска

#### 1. Dockerfile для Server (`Server/Dockerfile`)

```dockerfile
# Build stage
FROM gradle:8.5-jdk21 AS build
WORKDIR /app
COPY build.gradle.kts settings.gradle.kts ./
COPY src ./src
RUN gradle clean build -x test --no-daemon

# Run stage
FROM eclipse-temurin:21-jre-alpine
RUN apk add --no-cache curl
WORKDIR /app
RUN addgroup -g 1000 -S appgroup && adduser -u 1000 -S appuser -G appgroup
COPY --from=build /app/build/libs/SatelliteApp-1.0-SNAPSHOT.jar app.jar
USER appuser
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### 2. Dockerfile для Client (`Client/Dockerfile`)

```dockerfile
# Build stage
FROM gradle:8.5-jdk21 AS build
WORKDIR /app
COPY build.gradle.kts settings.gradle.kts ./
COPY src ./src
RUN gradle clean build -x test --no-daemon

# Run stage
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
RUN addgroup -g 1000 -S appgroup && adduser -u 1000 -S appuser -G appgroup
COPY --from=build /app/build/libs/SatelliteApp-1.0-SNAPSHOT.jar app.jar
USER appuser
EXPOSE 8081
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### 3. docker-compose.yml (в корне проекта)

```yaml
services:
  server:
    build: ./Server
    container_name: server
    environment:
      - SERVER_PORT=8080
    ports:
      - "8080:8080"
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/actuator/health"]
      interval: 10s
      timeout: 5s
      retries: 5

  mission-service:
    build: ./Client
    container_name: mission-service
    depends_on:
      server:
        condition: service_healthy
    environment:
      - SERVER_PORT=8081
      - APP_SPACE_CENTER_SERVICE_URL=http://server:8080/api
    ports:
      - "8081:8081"
```


### 🚀 Запуск системы

#### Шаг 1: Открыть терминал в корне проекта

```bash
cd /путь/к/project-root
```

#### Шаг 2: Собрать и запустить контейнеры

```bash
docker-compose up --build
```

**Что произойдёт:**
- Соберутся Docker-образы для Server и Client
- Запустятся контейнеры
- Server проверит свою готовность через healthcheck
- Client запустится только после готовности Server

#### Шаг 3: Дождаться запуска

Пример успешного запуска в логах:

```
server    | Started SpaceOperationCenterApplication in 3.5 seconds
mission-service | Started MissionSchedulerApplication in 2.1 seconds
```

#### Шаг 4: Фоновый запуск

```bash
# Запуск в фоне
docker-compose up --build -d

# Просмотр логов
docker-compose logs -f

# Просмотр логов конкретного сервиса
docker-compose logs -f server
docker-compose logs -f mission-service
```

### ✅ Проверка работоспособности

#### 1. Проверка Server

**В браузере:**
- Swagger UI: `http://localhost:8080/swagger-ui.html`
- Health check: `http://localhost:8080/actuator/health`

**Через curl:**
```bash
# Health check
curl http://localhost:8080/actuator/health

# Статус всех группировок
curl http://localhost:8080/api/constellations/status
```

#### 2. Проверка Client

**В браузере:**
- Список миссий: `http://localhost:8081/api/scheduler/missions`
- Статистика: `http://localhost:8081/api/scheduler/stats`

**Через curl:**
```bash

# Список миссий
curl http://localhost:8081/api/scheduler/missions

# Статистика
curl http://localhost:8081/api/scheduler/stats

# Ручной запуск миссии для группировки
curl -X POST "http://localhost:8081/api/scheduler/missions/constellation/Орбита-1/run"

# Ручной запуск миссии для спутника
curl -X POST "http://localhost:8081/api/scheduler/missions/satellite/Орбита-1/Связь-1/run"
```

#### 3. Проверка взаимодействия

```bash
# Посмотреть логи Client (должны быть вызовы к Server)
docker-compose logs mission-service | grep "Отправка запроса"

# Проверить что Client видит Server по имени
docker exec mission-service wget -O- http://server:8080/actuator/health
```

---

### Остановка системы

#### Остановка с сохранением контейнеров

```bash
# Остановить (Ctrl+C если запущено не в фоне)
docker-compose stop

# Запустить заново
docker-compose start
```

#### Полная остановка и удаление

```bash
# Остановить и удалить контейнеры
docker-compose down

# Остановить, удалить контейнеры и образы
docker-compose down --rmi all

# Остановить, удалить всё включая тома
docker-compose down -v
```

### Полезные команды для отладки

```bash
# Посмотреть все контейнеры
docker ps -a

# Посмотреть логи конкретного контейнера
docker logs server
docker logs mission-service

# Зайти внутрь контейнера
docker exec -it server sh
docker exec -it mission-service sh

# Проверить сеть между контейнерами
docker exec mission-service ping server

# Посмотреть переменные окружения в контейнере
docker exec mission-service env | sort

# Проверить использование ресурсов
docker stats
```

### 📝 Команды быстрого доступа

```bash
# Полный цикл (сборка + запуск + логи)
docker-compose up --build

# Фоновый запуск
docker-compose up --build -d

# Перезапуск
docker-compose restart

# Просмотр логов в реальном времени
docker-compose logs -f

# Остановка
docker-compose down

# Полная очистка
docker-compose down -v --rmi all
```

## ✅ Чек-лист успешного запуска

- [ ] `docker-compose up --build` выполняется без ошибок
- [ ] `curl http://localhost:8080/actuator/health` возвращает `{"status":"UP"}`
- [ ] В логах Client видно "✅ Зарегистрировано 3 миссий"
- [ ] Через минуту в логах Client появляются сообщения о выполнении миссий
- [ ] Swagger UI Server доступен: `http://localhost:8080/swagger-ui.html`


---

## 🚀 Запуск системы локально

### Предварительные требования
- Java 21+
- Gradle (или использовать встроенный wrapper)

### Порядок запуска

```bash
# 1. Запустить основной сервис (порт 8080)
cd Server
./gradlew bootRun

# 2. В другом терминале запустить планировщик (порт 8081)
cd Client
./gradlew bootRun
```

---

# 🖥️ Space Operation Center (Server)

## Общая информация

| Параметр | Значение |
|----------|----------|
| **Порт** | 8080 |
| **Контекст** | `/api` |
| **Основной класс** | `ru.bmstu.Main` |
| **Тип хранилища** | In-memory (HashMap) |

## Возможности сервиса

- ✅ Создание спутниковых группировок
- ✅ Добавление спутников связи и ДЗЗ
- ✅ Выполнение миссий для группировок
- ✅ Получение статуса системы
- ✅ Вывод спутников из эксплуатации
- ✅ AOP логирование времени выполнения методов

## Эндпоинты API

### 1. Управление группировками

#### `POST /api/constellations` — Создание группировки со спутниками

**Тело запроса:**
```json
{
  "constellationName": "Орбита-1",
  "satelliteParams": [
    {
      "type": "COMMUNICATION",
      "name": "Связь-1",
      "batteryLevel": 0.85,
      "bandwidth": 500
    },
    {
      "type": "IMAGING",
      "name": "ДЗЗ-1",
      "batteryLevel": 0.92,
      "resolution": 2.5
    }
  ]
}
```

**Ответ (200 OK):**
```json
{
  "constellationName": "Орбита-1",
  "message": "Группировка успешно создана"
}
```

---

#### `POST /api/constellations/satellites` — Добавление спутника в группировку

**Тело запроса:**
```json
{
  "constellationName": "Орбита-1",
  "satelliteParam": {
    "type": "IMAGING",
    "name": "ДЗЗ-3",
    "batteryLevel": 0.65,
    "resolution": 1.2
  }
}
```

**Ответ (200 OK):**
```json
{
  "message": "Спутник успешно добавлен в группировку Орбита-1"
}
```

---

#### `DELETE /api/constellations/{constellationName}/satellites/{satelliteName}` — Удаление спутника

**Пример:** `DELETE /api/constellations/Орбита-1/satellites/Связь-1`

**Ответ (200 OK):**
```json
{
  "success": true,
  "message": "Спутник Связь-1 успешно удален из группировки Орбита-1"
}
```

**Ответ (404 Not Found):**
```json
{
  "success": false,
  "message": "Спутник Связь-1 не найден в группировке Орбита-1"
}
```

---

### 2. Выполнение миссий

#### `POST /api/missions` — Выполнение миссий для группировок

**Тело запроса:**
```json
{
  "constellationNames": ["Орбита-1", "Орбита-2"],
  "activateBeforeMission": true,
  "showStatusAfterMission": true
}
```

**Ответ:** `200 OK` (без тела)

---

#### `POST /api/missions/full-cycle` — Полный цикл миссии

Создаёт группировку → активирует спутники → выполняет миссии → возвращает статус

**Тело запроса:** (как при создании группировки)

**Ответ (200 OK):**
```json
{
  "constellationName": "Орбита-2",
  "satelliteCount": 3,
  "satelliteStatuses": {
    "Связь-3": "Активен",
    "ДЗЗ-4": "Активен"
  },
  "batteryLevels": {
    "Связь-3": 0.9,
    "ДЗЗ-4": 0.8
  }
}
```

---

### 3. Получение информации

#### `GET /api/constellations/status` — Статус всех группировок

**Ответ (200 OK):**
```json
{
  "Орбита-1": {
    "constellationName": "Орбита-1",
    "satelliteCount": 4,
    "satelliteStatuses": {
      "Связь-1": "Активен",
      "ДЗЗ-1": "Не активен"
    },
    "batteryLevels": {
      "Связь-1": 0.75,
      "ДЗЗ-1": 0.3
    }
  }
}
```

---

#### `GET /api/constellations/{name}/status` — Статус конкретной группировки

**Пример:** `GET /api/constellations/Орбита-1/status`

**Ответ:** (как выше, но для одной группировки)

---

#### `GET /api/overview` — Сводка по системе

**Ответ (200 OK):**
```json
{
  "totalConstellations": 2,
  "totalSatellites": 7,
  "activeSatellites": 4,
  "inactiveSatellites": 3,
  "criticalBatterySatellites": 1,
  "constellations": ["Орбита-1", "Орбита-2"]
}
```

---

### 4. Health Check

#### `GET /actuator/health` — Проверка доступности

**Ответ (200 OK):**
```json
{
  "status": "UP"
}
```

---

## Модели данных (Server)

### Типы спутников

| Тип | Параметры | Особенности |
|-----|-----------|-------------|
| `COMMUNICATION` | `bandwidth` (Мбит/с) | Передача данных, потребление 5% энергии |
| `IMAGING` | `resolution` (м/пиксель) | Съёмка территории, потребление 8% энергии |

### Структуры DTO

```java
// Запрос на создание группировки
CreateConstellationRequest {
    String constellationName;
    List<SatelliteParam> satelliteParams;
}

// Базовый класс параметров спутника (полиморфный)
SatelliteParam {
    SatelliteType type;  // COMMUNICATION или IMAGING
    String name;
    double batteryLevel;
}

// Запрос на выполнение миссии
MissionRequest {
    List<String> constellationNames;
    boolean activateBeforeMission;
    boolean showStatusAfterMission;
}

// Ответ со статусом группировки
ConstellationStatusResponse {
    String constellationName;
    int satelliteCount;
    Map<String, String> satelliteStatuses;  // имя → статус
    Map<String, Double> batteryLevels;      // имя → уровень заряда
}
```

---

# ⏰ Mission Scheduler (Client)

## Общая информация

| Параметр | Значение |
|----------|----------|
| **Порт** | 8081 |
| **Контекст** | `/api/scheduler` |
| **Основной класс** | `ru.bmstu.scheduler.MissionSchedulerApplication` |
| **Пул потоков** | 5 |
| **Тип планирования** | Cron (6 полей, включая секунды) |

## Возможности сервиса

- ✅ Чтение миссий из `application.yaml`
- ✅ Автоматический запуск по cron-расписанию
- ✅ Ручной запуск миссий через REST API
- ✅ Просмотр списка миссий
- ✅ Статистика выполнения
- ✅ Health check (проверка доступности основного сервиса)
- ✅ Graceful shutdown (завершение запущенных задач)

## Конфигурация миссий (`application.yaml`)

```yaml
server:
  port: 8081

app:
  space-center-service:
    url: "http://localhost:8080/api"
    missions:
      - targetType: CONSTELLATION
        constellationName: "Орбита-1"
        cron: "0 */1 * * * *"           # каждую минуту

      - targetType: CONSTELLATION
        constellationName: "Орбита-2"
        cron: "0 */2 * * * *"           # каждые 2 минуты

      - targetType: SINGLE_SATELLITE
        constellationName: "Орбита-1"
        satelliteName: "Связь-1"
        cron: "0 */3 * * * *"           # каждые 3 минуты

logging:
  level:
    ru.bmstu.scheduler: INFO
```

## Эндпоинты API (Scheduler)

### 1. Просмотр миссий

#### `GET /api/scheduler/missions` — Список всех миссий

**Ответ (200 OK):**
```json
[
  {
    "targetType": "CONSTELLATION",
    "constellationName": "Орбита-1",
    "satelliteName": null,
    "cron": "0 */1 * * * *"
  },
  {
    "targetType": "SINGLE_SATELLITE",
    "constellationName": "Орбита-1",
    "satelliteName": "Связь-1",
    "cron": "0 */3 * * * *"
  }
]
```

---

#### `GET /api/scheduler/missions/{index}` — Миссия по индексу

**Пример:** `GET /api/scheduler/missions/0`

**Ответ (200 OK):** (как элемент массива выше)

**Ответ (404 Not Found):** при неверном индексе

---

### 2. Ручной запуск миссий

#### `POST /api/scheduler/missions/constellation/{constellationName}/run` — Запуск для группировки

**Параметры:**
- `activateBeforeMission` (query, default: `true`) — активировать ли спутники

**Пример:** `POST /api/scheduler/missions/constellation/Орбита-1/run?activateBeforeMission=true`

**Ответ (200 OK):**
```json
{
  "status": "success",
  "message": "Миссия для группировки Орбита-1 успешно выполнена"
}
```

**Ответ (500 Internal Server Error):**
```json
{
  "status": "error",
  "message": "Ошибка при выполнении миссии для группировки Орбита-1"
}
```

---

#### `POST /api/scheduler/missions/satellite/{constellationName}/{satelliteName}/run` — Запуск для спутника

**Параметры:**
- `activateBeforeMission` (query, default: `true`)

**Пример:** `POST /api/scheduler/missions/satellite/Орбита-1/Связь-1/run`

**Ответ:** (аналогично запуску для группировки)

---

### 3. Статистика и мониторинг

#### `GET /api/scheduler/stats` — Статистика планировщика

**Ответ (200 OK):**
```json
{
  "totalMissionsConfigured": 3,
  "schedulerRunning": true,
  "missionsByType": {
    "CONSTELLATION": 2,
    "SINGLE_SATELLITE": 1
  }
}
```

---

#### `GET /api/scheduler/health` — Health check (доступность основного сервиса)

**Ответ (200 OK) — сервис доступен:**
```json
{
  "status": "UP",
  "service": "mission-scheduler",
  "mainServiceUrl": "http://localhost:8080/api"
}
```

**Ответ (503 Service Unavailable) — сервис недоступен:**
```json
{
  "status": "DOWN",
  "service": "mission-scheduler",
  "mainServiceUrl": "http://localhost:8080/api"
}
```

---

## Логирование (Client)

При успешном запуске миссии:
```
🕐 [14:30:00] Запуск запланированной миссии для группировки: Орбита-1
📡 Отправка запроса на выполнение миссии для группировки: Орбита-1
✅ Миссия для группировки Орбита-1 успешно выполнена
```

При ошибке:
```
❌ Ошибка при выполнении миссии для группировки Орбита-1: Connection refused
```

---

## Модели данных (Client)

```java
// Конфигурация миссии из YAML
MissionConfig {
    String targetType;           // CONSTELLATION или SINGLE_SATELLITE
    String constellationName;
    String satelliteName;        // только для SINGLE_SATELLITE
    String cron;                 // cron-выражение
}

// Запрос к основному сервису (для группировки)
MissionRequest {
    List<String> constellationNames;
    boolean activateBeforeMission;
    boolean showStatusAfterMission;
}

// Запрос к основному сервису (для спутника)
SingleSatelliteMissionRequest {
    String constellationName;
    String satelliteName;
    boolean activateBeforeMission;
}
```

---

## 🔄 Сценарии работы

### Сценарий 1: Автоматическое выполнение миссий

1. Планировщик стартует, читает `application.yaml`
2. Регистрирует 3 задачи в `TaskScheduler`
3. **Через 1 минуту** → выполняется миссия для группировки "Орбита-1"
4. **Через 2 минуты** → миссия для "Орбита-2"
5. **Через 3 минуты** → миссия для спутника "Связь-1"

### Сценарий 2: Ручной запуск через API

```bash
# Ручной запуск миссии для группировки
curl -X POST "http://localhost:8081/api/scheduler/missions/constellation/Орбита-1/run"

# Просмотр статистики
curl http://localhost:8081/api/scheduler/stats

# Проверка доступности основного сервиса
curl http://localhost:8081/api/scheduler/health
```

### Сценарий 3: Обработка ошибок

Если основной сервис (порт 8080) недоступен:
- Планировщик логирует ошибку
- Миссия считается проваленной
- Следующие запуски по расписанию продолжаются (планировщик не останавливается)

---

## 🛠️ Технический стек

| Компонент | Server | Client |
|-----------|--------|--------|
| **Java** | 21 | 21 |
| **Spring Boot** | 3.4.2 | 3.4.2 |
| **HTTP клиент** | — | RestClient |
| **Планировщик** | — | TaskScheduler + CronTrigger |
| **Документация API** | Swagger/OpenAPI (springdoc) | Swagger/OpenAPI |
| **Логирование** | System.out () + AOP | SLF4J |
| **Сборка** | Gradle (Kotlin DSL) | Gradle (Kotlin DSL) |
| **Библиотеки** | Lombok | Lombok |

---

## Тестовые запросы (curl)

### Server (порт 8080)

```bash
# 1. Создать группировку
curl -X POST http://localhost:8080/api/constellations \
  -H "Content-Type: application/json" \
  -d '{
    "constellationName": "Тест-Группа",
    "satelliteParams": [
      {"type": "COMMUNICATION", "name": "Тест-Связь", "batteryLevel": 0.9, "bandwidth": 100},
      {"type": "IMAGING", "name": "Тест-ДЗЗ", "batteryLevel": 0.8, "resolution": 1.5}
    ]
  }'

# 2. Получить статус всех группировок
curl http://localhost:8080/api/constellations/status

# 3. Выполнить миссию
curl -X POST http://localhost:8080/api/missions \
  -H "Content-Type: application/json" \
  -d '{"constellationNames": ["Тест-Группа"], "activateBeforeMission": true, "showStatusAfterMission": true}'

# 4. Удалить спутник
curl -X DELETE http://localhost:8080/api/constellations/Тест-Группа/satellites/Тест-Связь

# 5. Получить сводку
curl http://localhost:8080/api/overview
```

### Client (порт 8081)

```bash
# 1. Просмотреть все миссии
curl http://localhost:8081/api/scheduler/missions

# 2. Ручной запуск миссии для группировки
curl -X POST "http://localhost:8081/api/scheduler/missions/constellation/Орбита-1/run"

# 3. Ручной запуск для спутника
curl -X POST "http://localhost:8081/api/scheduler/missions/satellite/Орбита-1/Связь-1/run"

# 4. Статистика
curl http://localhost:8081/api/scheduler/stats

# 5. Health check (проверка доступности основного сервиса)
curl http://localhost:8081/api/scheduler/health
```

---

## Примечания

1. **Cron-выражения** в планировщике используют 6 полей (включая секунды)
2. При запуске планировщика **обязательно должен быть запущен** основной сервис (порт 8080)
3. Все миссии планируются при старте и **не сохраняются** между перезапусками
4. Для просмотра документации API после установки зависимостей:
   - Server: `http://localhost:8080/swagger-ui.html`
   - Client: `http://localhost:8081/swagger-ui.html`
5. Основной сервис использует **in-memory** хранилище — данные теряются при перезапуске
