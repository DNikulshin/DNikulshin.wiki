# Implementation & Migration

## 51. Как строить проект с нуля

### Шаг 1. Создать monorepo

```text
pnpm
+
workspace
+
turbo
```

### Шаг 2. Создать минимальный набор apps

Например:

```text
apps/
├── gateway/
└── api/
```

Не создавать заранее множество сервисов без реальной необходимости.

### Шаг 3. Определить capabilities

Например:

```text
authentication
users
orders
payments
notifications
```

### Шаг 4. Определить ownership

```text
auth → authentication
users → users
orders → orders
```

### Шаг 5. Определить data ownership

```text
auth → auth DB
users → users DB
orders → orders DB
```

### Шаг 6. Определить contracts

```text
packages/contracts
```

только для реальных межсервисных границ.

### Шаг 7. Внутри каждого сервиса применить ED

```text
app/
features/
services/
shared/
```

### Шаг 8. Настроить dependency rules

Проверить:

```text
apps → packages
```

и:

```text
app → features → services → shared
```

### Шаг 9. Настроить Turbo

```text
build
test
lint
typecheck
dev
```

### Шаг 10. Только затем Docker/CI/CD

```text
build
 ↓
image
 ↓
registry
 ↓
deploy
```

---

## 52. Migration existing system

Для существующего проекта миграция должна быть постепенной.

```text
existing application
        │
        ▼
identify capabilities
        │
        ▼
identify ownership
        │
        ▼
introduce workspace boundaries
        │
        ▼
extract packages only where justified
        │
        ▼
extract microservices only where justified
```

---
