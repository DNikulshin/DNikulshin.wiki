# PNPM Workspaces

PNPM отвечает за workspace и dependency management.

```yaml
packages:
  - "apps/*"
  - "packages/*"
  - "tooling/*"
```

Workspace dependency:

```json
{
  "dependencies": {
    "@repo/contracts": "workspace:*"
  }
}
```

Разделение ответственности:

```text
PNPM       = source/dependency graph
Turborepo  = task graph
Docker     = runtime/delivery boundary
```
