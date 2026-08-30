# Pattern Overview

ED Microservices Monorepo объединяет:

- PNPM Workspaces — source/dependency graph;
- Turborepo — task graph и incremental execution;
- Microservices — runtime/deployment boundaries;
- Evolutionary Design — внутреннюю организацию ответственности;
- Contracts — явные integration boundaries.

## Четыре вопроса

```text
MONOREPO      → где находится код?
MICROSERVICE  → кто владеет runtime capability?
ED            → как организована внутренняя ответственность?
CONTRACT      → как сервис взаимодействует с внешним миром?
```

## Главный принцип

> Local first → Reuse second → Extract only when justified → Deploy independently when ownership becomes autonomous.

Единый repository не делает систему монолитом.
