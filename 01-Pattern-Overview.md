# Pattern Overview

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
