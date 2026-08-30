# Implementation Guide

1. Создать PNPM monorepo.
2. Добавить Turborepo.
3. Создать минимальный набор `apps`.
4. Определить business capabilities.
5. Определить ownership.
6. Определить data ownership.
7. Определить integration contracts.
8. Применить внутри сервисов:

```text
app/
features/
services/
shared/
```

9. Настроить dependency rules.
10. Настроить `build`, `test`, `lint`, `typecheck`, `dev`.
11. Добавить Docker/runtime delivery.
12. Добавить CI architecture checks.

Не создавать десятки микросервисов заранее.
