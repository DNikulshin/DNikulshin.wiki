# Turborepo

Turborepo управляет задачами:

```text
build
test
lint
typecheck
dev
```

Базовая конфигурация:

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
    "lint": { "outputs": [] },
    "typecheck": { "outputs": [] },
    "dev": {
      "cache": false,
      "persistent": true
    }
  }
}
```

Пример:

```bash
pnpm turbo build --filter=@repo/orders
```

Task graph не является runtime graph.
