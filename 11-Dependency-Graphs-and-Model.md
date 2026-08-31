# Dependency Graphs & Full Model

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
