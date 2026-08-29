# Evolutionary Design Microservices Monorepo Pattern

## PNPM Workspaces + Turborepo

### Версия 1.0

---

## 1. Что такое ED Microservices Monorepo

**ED Microservices Monorepo** — практический паттерн проектирования и организации микросервисной системы, в котором:

- исходный код сервисов находится в едином monorepo;
- `pnpm workspaces` управляет workspace и dependency boundaries;
- `Turborepo` управляет task graph и incremental execution;
- каждый микросервис является самостоятельной runtime/deployment единицей;
- каждый сервис может использовать внутреннюю модель Evolutionary Design;
- межсервисное взаимодействие происходит через явные API/events/contracts;
- общий код выделяется только после доказанной необходимости повторного использования;
- архитектура эволюционирует вместе с системой, сохраняя устойчивые границы ответственности.

Главная идея:

> **Monorepo не является монолитом.**

Единый repository определяет организацию исходного кода.

Микросервис определяет runtime и deployment boundary.

ED определяет внутреннюю архитектуру сервиса.

---

## 2. Главная архитектурная модель

Паттерн состоит из нескольких уровней:

```text
                         SYSTEM
                           │
                           ▼
                      MONOREPO
                           │
              ┌────────────┴────────────┐
              │                         │
             apps                    packages
              │                         │
              ▼                         ▼
        MICROservices              shared capabilities
              │
              ▼
          ED SERVICE
              │
      ┌───────┼────────┐
      ▼       ▼        ▼
     app   features  services
                       │
                       ▼
                     shared
```

Таким образом:

```text
Monorepo
    ↓
Microservices
    ↓
ED architecture
    ↓
Application capabilities
```

---

## 3. Главная идея: граница ответственности

Структура проекта не должна строиться вокруг технического типа файла.

Не:

```text
components/
hooks/
utils/
services/
api/
types/
```

а:

```text
apps/
packages/
tooling/
infrastructure/
```

и уже **внутри конкретного сервиса**:

```text
app/
features/
services/
shared/
```

Ключевой принцип:

> **Каталог должен отражать архитектурную ответственность, а не тип исходного файла.**

---

## 4. Два уровня архитектуры

В ED Microservices Monorepo существуют **две независимые архитектурные границы**.

### Уровень 1 — система

```text
apps/
packages/
tooling/
infrastructure/
```

Он определяет:

- какие deployable units существуют;
- какие shared packages существуют;
- какие tooling packages используются;
- как организована инфраструктура.

### Уровень 2 — микросервис

```text
app/
features/
services/
shared/
```

Он определяет внутреннюю структуру конкретного сервиса.

Получается:

```text
                    MONOREPO
                       │
        ┌──────────────┼──────────────┐
        │              │              │
      auth           users          orders
        │              │              │
        ▼              ▼              ▼
       ED             ED             ED
        │              │              │
     app/...         app/...        app/...
```

---

## 5. Каноническая структура monorepo

Базовый reference tree:

```text
repository/
│
├── apps/
│   ├── gateway/
│   ├── auth/
│   ├── users/
│   ├── orders/
│   └── notifications/
│
├── packages/
│   ├── contracts/
│   ├── config/
│   ├── logger/
│   ├── errors/
│   └── observability/
│
├── tooling/
│   ├── eslint/
│   ├── prettier/
│   └── typescript/
│
├── infrastructure/
│   ├── docker/
│   ├── compose/
│   └── k8s/
│
├── .github/
│   └── workflows/
│
├── package.json
├── pnpm-workspace.yaml
├── pnpm-lock.yaml
└── turbo.json
```

Необязательно создавать всю структуру заранее.

Структура должна **эволюционировать вместе с реальными потребностями**.

---

## 6. `apps`

`apps` содержит самостоятельные application/deployment units.

Например:

```text
apps/
├── gateway/
├── auth/
├── users/
└── orders/
```

Каждый каталог представляет отдельный сервис:

```text
apps/auth
apps/users
apps/orders
```

Каждый сервис должен иметь собственный:

```text
package.json
tsconfig.json
Dockerfile
runtime configuration
entrypoint
tests
```

Сервис может независимо:

- запускаться;
- тестироваться;
- собираться;
- контейнеризироваться;
- деплоиться;
- масштабироваться.

---

## 7. Microservice ≠ package

`packages/logger`:

```text
reusable library
```

`apps/orders`:

```text
deployable application
```

Поэтому:

```text
packages/logger
```

не является микросервисом.

А:

```text
apps/orders
```

является потенциально самостоятельной runtime-единицей.

---

## 8. Внутренняя структура микросервиса

Каждый сервис может использовать ED:

```text
apps/orders/
│
├── src/
│   ├── app/
│   ├── features/
│   ├── services/
│   └── shared/
│
├── tests/
│
├── Dockerfile
├── package.json
├── tsconfig.json
└── .env.example
```

Например:

```text
apps/orders/
└── src/
    ├── app/
    │
    ├── features/
    │   ├── order-creation/
    │   ├── order-cancellation/
    │   └── order-history/
    │
    ├── services/
    │   ├── payment/
    │   └── notification/
    │
    └── shared/
        ├── lib/
        ├── config/
        └── domain/
```

Таким образом исходная модель:

```text
app
features
services
shared
```

становится **внутренним стандартом каждого сервиса**.

---

## 9. `app` внутри микросервиса

`app` является runtime/composition layer.

Он отвечает за:

- bootstrap;
- dependency composition;
- runtime adapters;
- transport entrypoints;
- middleware;
- lifecycle;
- configuration wiring.

Принцип:

> **`app` подключает функциональность, но не владеет реализацией бизнес-функциональности.**

Например:

```text
app/
├── main.ts
├── router.ts
├── providers.ts
└── bootstrap.ts
```

---

## 10. `features`

`feature` — законченная capability или business operation.

Например:

```text
features/
├── user-registration/
├── password-reset/
├── order-creation/
├── order-cancellation/
└── payment-processing/
```

Feature определяется как самостоятельный кусок функциональности с законченным пользовательским или бизнес-смыслом.

---

## 11. Структура feature

Минимальная feature:

```text
features/order-creation/
└── index.ts
```

По мере роста:

```text
features/order-creation/
├── index.ts
├── _api.ts
├── ui/
├── model/
├── lib/
└── __tests__/
```

Не следует создавать все каталоги заранее.

Правило:

> **Local first → Reuse second → Extract only when justified.**

---

## 12. `services` внутри микросервиса

Необходимо различать два понятия:

```text
Microservice
    ↓
apps/orders
```

и:

```text
Internal service
    ↓
apps/orders/src/services/payment
```

Internal service — самостоятельный механизм **внутри конкретного микросервиса**.

Например:

```text
services/
├── payment/
├── notification/
└── storage/
```

Он может использоваться несколькими features одного сервиса.

---

## 13. Feature → service

Допустимое направление:

```text
feature
   │
   ▼
service
   │
   ▼
shared
```

Например:

```text
order-creation
      │
      ▼
payment-service
      │
      ▼
shared
```

Service не должен зависеть от feature.

---

## 14. `shared`

`shared` остаётся фундаментом **конкретного сервиса**.

Например:

```text
shared/
├── lib/
├── config/
├── api/
└── domain/
```

Он не должен знать о:

```text
features/
services/
```

То есть:

```text
shared → feature
shared → service
```

запрещено.

---

## 15. Dependency Direction внутри сервиса

Каноническая модель:

```text
                app
                 │
                 ▼
             features
                 │
                 ▼
              services
                 │
                 ▼
               shared
```

Матрица:

| From | Allowed |
|---|---|
| `app` | `features`, `services`, `shared` |
| `features` | `services`, `shared` |
| `services` | `shared` |
| `shared` | external libraries / own shared layer |

Запрещается:

```text
shared → features
shared → services
services → features
```

И по умолчанию:

```text
feature A → feature B
```

не допускается.

---

## 16. Dependency Direction между микросервисами

Нельзя:

```text
orders
  ↓
users source code
```

То есть:

```ts
import { UserService } from '@services/users';
```

не является способом интеграции микросервисов.

Правильно:

```text
orders
   │
   ├── HTTP
   ├── gRPC
   └── Message/Event
   │
   ▼
users
```

Микросервисы не должны использовать исходный код друг друга как внутреннюю библиотеку.

---

## 17. Runtime boundary

```text
┌──────────────┐
│ orders       │
│              │
│ own code     │
│ own runtime  │
│ own config   │
└──────┬───────┘
       │
       │ network
       ▼
┌──────────────┐
│ users        │
│              │
│ own code     │
│ own runtime  │
│ own config   │
└──────────────┘
```

Это позволяет каждому сервису иметь независимый lifecycle.

---

## 18. `packages`

`packages` содержит код, который **доказанно является общим**.

Например:

```text
packages/
├── contracts/
├── logger/
├── errors/
├── config/
└── observability/
```

`packages` не является глобальной свалкой shared-кода.

Правило:

```text
service-local
      │
      │ proven reuse
      ▼
workspace package
```

---

## 19. Когда код переносится из сервиса в package

Начинаем:

```text
apps/orders/src/shared/lib/foo.ts
```

Позже обнаруживаем:

```text
orders → foo
users  → foo
auth   → foo
```

и `foo` действительно не содержит service-specific semantics.

Тогда:

```text
apps/orders/src/shared/lib/foo.ts
```

может эволюционировать в:

```text
packages/foo/
```

Это результат доказанной потребности, а не обязательный рефакторинг.

---

## 20. `contracts`

Особое место занимают contracts:

```text
packages/contracts/
├── auth/
├── users/
├── orders/
└── events/
```

Contracts могут описывать:

```text
HTTP API
DTO
events
message schemas
validation schemas
protocol definitions
```

Но contracts не должны содержать implementation.

Плохо:

```text
packages/contracts/
└── UserService.ts
```

Хорошо:

```text
packages/contracts/
└── users/
    └── user-created.ts
```

Например:

```ts
export interface UserCreatedEvent {
  userId: string;
  email: string;
  createdAt: string;
}
```

---

## 21. Contract ≠ shared business logic

Различаем:

```text
Contract
```

и:

```text
Business implementation
```

Contract говорит:

```text
что сервис предоставляет
```

Implementation говорит:

```text
как сервис это делает
```

Поэтому:

```text
packages/contracts
```

может быть общим.

Но:

```text
apps/users/src/features/user-creation
```

остаётся владельцем реализации.

---

## 22. Публичные API packages

Workspace package должен иметь явную public boundary.

Например:

```text
packages/contracts/
├── index.ts
├── auth/
├── users/
└── orders/
```

Внешний код:

```ts
import { UserCreatedEvent } from '@repo/contracts';
```

а не:

```ts
import { UserCreatedEvent } from '@repo/contracts/users/events/user-created';
```

Публичная граница позволяет менять внутреннюю структуру package без изменения всех consumers.

---

## 23. PNPM Workspaces

Корневой:

```yaml
packages:
  - "apps/*"
  - "packages/*"
  - "tooling/*"
```

Каждый workspace является самостоятельным package.

Например:

```json
{
  "name": "@repo/orders",
  "private": true,
  "version": "1.0.0"
}
```

Другой workspace может использовать package:

```json
{
  "dependencies": {
    "@repo/contracts": "workspace:*"
  }
}
```

Получаем dependency graph:

```text
@repo/orders
      │
      ▼
@repo/contracts
```

---

## 24. Что делает PNPM

PNPM отвечает за:

```text
workspace
dependencies
lockfile
package resolution
package linking
```

PNPM не отвечает за:

```text
runtime communication
deployment
service discovery
container orchestration
```

Это разные уровни системы.

---

## 25. Что делает Turborepo

Turborepo отвечает за execution graph:

```text
build
test
lint
typecheck
```

Например:

```text
contracts:build
       │
       ▼
orders:build
       │
       ▼
gateway:build
```

Turborepo позволяет:

- выполнять задачи с учётом dependency graph;
- не выполнять ненужные задачи;
- использовать cache;
- выполнять задачи параллельно;
- фильтровать workspace packages.

---

## 26. Канонический `turbo.json`

Базовая модель:

```json
{
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**"]
    },
    "test": {
      "dependsOn": ["^build"],
      "outputs": []
    },
    "lint": {
      "outputs": []
    },
    "typecheck": {
      "outputs": []
    },
    "dev": {
      "cache": false,
      "persistent": true
    }
  }
}
```

Важно:

```text
PNPM
  dependency graph

Turbo
  task graph
```

Они связаны, но не являются одним и тем же механизмом.

---

## 27. Build Graph

Например:

```text
packages/contracts
        │
        ▼
apps/orders
        │
        ▼
apps/gateway
```

Turborepo может превратить это в:

```text
contracts:build
        │
        ▼
orders:build
        │
        ▼
gateway:build
```

Независимые ветки могут выполняться параллельно:

```text
              contracts
              /       \
             ▼         ▼
          orders      users
             │         │
             └────┬────┘
                  ▼
               gateway
```

---

## 28. Incremental development

Если изменён только:

```text
apps/orders
```

не обязательно пересобирать весь repository.

Например:

```bash
pnpm turbo build --filter=@repo/orders
```

Архитектурная модель:

```text
repository
     │
     ├── unchanged
     │      X
     │
     └── changed
            │
            ▼
         orders
            │
            ▼
          build
```

---

## 29. Docker boundary

Каждый microservice получает собственный image:

```text
apps/
├── auth/Dockerfile
├── users/Dockerfile
├── orders/Dockerfile
└── gateway/Dockerfile
```

Например:

```text
GHCR
│
├── auth:1.0.0
├── users:1.0.0
├── orders:1.0.0
└── gateway:1.0.0
```

Docker реализует:

> **runtime isolation and delivery boundary.**

---

## 30. Deployment independence

Изменение:

```text
apps/orders
```

не должно автоматически означать необходимость нового runtime процесса:

```text
auth
users
```

Если dependency graph и release policy это позволяют:

```text
orders
   │
   ▼
orders image
   │
   ▼
deploy orders
```

остальные сервисы остаются неизменными.

---

## 31. Database ownership

Микросервис должен владеть своими данными.

Каноническая модель:

```text
auth
 │
 ▼
Auth DB

users
 │
 ▼
Users DB

orders
 │
 ▼
Orders DB
```

Сервис не должен напрямую читать или изменять таблицы другого сервиса.

Нежелательно:

```text
orders
  └──────► users_db.users
```

Правильная модель:

```text
orders
   │
   ├── API
   │
   └── events
        │
        ▼
      users
```

---

## 32. Data ownership как архитектурная граница

```text
Service owns:
    code
    business rules
    API
    data
```

Другой сервис получает необходимую информацию через контракт.

Это уменьшает скрытые coupling points.

---

## 33. Межсервисное взаимодействие

Возможны различные transport mechanisms:

```text
Service A
    │
    ├── HTTP
    ├── gRPC
    └── Message Broker
            │
            ▼
        Service B
```

Конкретный транспорт не является главным элементом паттерна.

Главное:

> **Граница взаимодействия должна быть явной.**

---

## 34. Synchronous communication

Например:

```text
orders
   │
   │ GET /users/:id
   ▼
users
```

Преимущество:

- простой request/response;
- непосредственный результат операции.

Недостаток:

- runtime coupling;
- зависимость доступности;
- latency propagation.

---

## 35. Asynchronous communication

Например:

```text
orders
   │
   │ OrderCreated
   ▼
Message Broker
   │
   ├──────► notifications
   │
   └──────► analytics
```

Это уменьшает непосредственную runtime связанность между consumers.

---

## 36. Events

Event должен описывать факт:

```text
UserCreated
OrderCreated
PaymentCompleted
```

а не внутренний метод класса:

```text
executeUserInternalProcess
```

Событие представляет **контракт**, а не implementation detail.

---

## 37. Архитектурная модель dependencies

В результате существуют три разных graph:

```text
1. SOURCE GRAPH

pnpm
 │
 ▼
package dependencies


2. TASK GRAPH

Turborepo
 │
 ▼
build/test/lint


3. RUNTIME GRAPH

network/events
 │
 ▼
microservice communication
```

Их нельзя смешивать.

---

## 38. Полная модель

```text
                         CLIENTS
                            │
                            ▼
                     ┌─────────────┐
                     │   Gateway   │
                     └──────┬──────┘
                            │
             ┌──────────────┼──────────────┐
             ▼              ▼              ▼
           Auth           Users          Orders
             │              │              │
             ▼              ▼              ▼
          Auth DB        Users DB       Orders DB


══════════════════════ MONOREPO ══════════════════════

                         PNPM
                          │
                  dependency graph
                          │
                       TURBO
                          │
                     task graph
                          │
       ┌──────────────────┼──────────────────┐
       ▼                  ▼                  ▼
    auth app           users app          orders app
       │                  │                  │
       ▼                  ▼                  ▼
      ED                 ED                 ED
       │                  │                  │
 app/features/...   app/features/...   app/features/...


packages/
├── contracts
├── logger
├── config
├── errors
└── observability


══════════════════════ DELIVERY ══════════════════════

                     Docker
                       │
                       ▼
                      GHCR
                       │
                       ▼
                    Deploy
```

---

## 39. Четыре главных уровня ответственности

```text
MONOREPO
→ Где находится код?

MICROSERVICE
→ Кто владеет runtime capability?

ED
→ Как организована внутренняя ответственность?

CONTRACT
→ Как сервис взаимодействует с внешним миром?
```

---

## 40. Каноническая dependency matrix

### На уровне monorepo

```text
apps
  ↓
packages
```

### Внутри service

```text
app
 ↓
features
 ↓
services
 ↓
shared
```

### Между services

```text
service A
    │
    │ API / Event
    ▼
service B
```

Не:

```text
service A
    ↓
service B source code
```

---

## 41. Что запрещено

### 41.1 Shared → application

```text
packages/logger
      X
      ↓
apps/orders
```

### 41.2 Service → feature

```text
internal service
      X
      ↓
feature
```

### 41.3 Feature → feature

По умолчанию:

```text
feature A
    X
    ↓
feature B
```

Если такая зависимость становится постоянной, нужно пересмотреть границы.

### 41.4 Microservice → microservice source

```text
orders
   X
   ↓
users/src/*
```

### 41.5 Service → чужая database

```text
orders
   X
   ↓
users DB
```

### 41.6 Global dumping ground

Не создавать без конкретной архитектурной ответственности:

```text
packages/common/
packages/utils/
packages/shared/
packages/misc/
```

---

## 42. Антипаттерн: Monolith Monorepo

Плохая структура:

```text
apps/
└── backend/
    ├── users/
    ├── orders/
    ├── payments/
    └── notifications/
```

если всё работает как единый runtime и модули напрямую импортируют друг друга.

Это может быть **modular monolith**, но не микросервисная архитектура.

Monorepo сам по себе не делает систему микросервисной.

---

## 43. Антипаттерн: Shared Everything

Плохая модель:

```text
packages/shared/
├── database/
├── users/
├── orders/
├── auth/
├── payment/
└── random/
```

В результате:

```text
auth
  ↕
shared
  ↕
users
  ↕
orders
```

возникает скрытая связанность.

Правило:

> **Сначала локализуй ответственность. Потом докажи переиспользуемость.**

---

## 44. Антипаттерн: Common Types

Плохой вариант:

```text
packages/types/
├── User.ts
├── Order.ts
├── Payment.ts
├── Sess