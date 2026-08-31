# Turborepo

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
