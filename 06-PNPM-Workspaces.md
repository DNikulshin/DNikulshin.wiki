# PNPM Workspaces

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
