# Final Standard & Reference

## 57. Каноническая формула

> **Local first → Reuse second → Extract only when justified → Deploy independently when ownership becomes autonomous.**

По-русски:

> **Сначала локализуй ответственность. Затем докажи переиспользуемость. Только после этого выноси код в общий package. Выделяй отдельный микросервис только тогда, когда capability получает самостоятельный ownership и runtime boundary.**

---

## 58. Четыре архитектурных принципа

### 1. Ownership

Каждая responsibility имеет владельца.

### 2. Boundary

Каждый владелец имеет явную границу.

### 3. Direction

Зависимости движутся в предсказуемом направлении.

### 4. Evolution

Границы меняются вместе с системой, а не проектируются раз и навсегда.

---

## 59. Full Reference Tree

```text
repository/
│
├── apps/
│   │
│   ├── gateway/
│   │   ├── src/
│   │   │   ├── app/
│   │   │   ├── features/
│   │   │   ├── services/
│   │   │   └── shared/
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   └── Dockerfile
│   │
│   ├── auth/
│   │   ├── src/
│   │   │   ├── app/
│   │   │   ├── features/
│   │   │   ├── services/
│   │   │   └── shared/
│   │   ├── package.json
│   │   └── Dockerfile
│   │
│   ├── users/
│   │   ├── src/
│   │   │   ├── app/
│   │   │   ├── features/
│   │   │   ├── services/
│   │   │   └── shared/
│   │   ├── package.json
│   │   └── Dockerfile
│   │
│   └── orders/
│       ├── src/
│       │   ├── app/
│       │   ├── features/
│       │   ├── services/
│       │   └── shared/
│       ├── package.json
│       └── Dockerfile
│
├── packages/
│   ├── contracts/
│   ├── logger/
│   ├── config/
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

---

## 60. One-page Rule Set

```text
1. Monorepo is not a monolith.

2. apps contain deployable applications.

3. Each microservice owns its runtime boundary.

4. Each microservice may use ED internally.

5. app = runtime/composition.

6. features = capabilities.

7. services = reusable independent mechanisms
   inside a service.

8. shared = local foundation.

9. packages = proven cross-service reuse.

10. contracts = explicit integration boundary.

11. Microservices never import each other's source code.

12. Services communicate through explicit contracts.

13. A service owns its data.

14. Do not access another service's database directly.

15. app → features → services → shared.

16. apps → packages.

17. packages must not depend on apps.

18. shared must not depend on application layers.

19. service must not depend on feature.

20. feature-to-feature dependencies are exceptional.

21. Keep code local until reuse is proven.

22. Do not create global dumping grounds.

23. Do not create empty architectural folders.

24. Public module APIs should be explicit.

25. PNPM manages dependencies.

26. Turborepo manages task execution.

27. Docker manages runtime isolation.

28. CI/CD manages delivery.

29. Build graph is not runtime graph.

30. Architecture evolves with the system.
```

---

## 61. Каноническая модель ED Microservices

```text
                         SYSTEM
                           │
                           ▼
                     ┌───────────┐
                     │ MONOREPO  │
                     └─────┬─────┘
                           │
                 PNPM dependency graph
                           │
                           ▼
             ┌─────────────────────────┐
             │          APPS           │
             └────────────┬────────────┘
                          │
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
        AUTH            USERS           ORDERS
          │               │               │
          ▼               ▼               ▼
        ┌────┐          ┌────┐          ┌────┐
        │ ED │          │ ED │          │ ED │
        └─┬──┘          └─┬──┘          └─┬──┘
          │               │               │
          ▼               ▼               ▼
        app             app             app
          │               │               │
          ▼               ▼               ▼
      features        features        features
          │               │               │
          ▼               ▼               ▼
      services        services        services
          │               │               │
          ▼               ▼               ▼
       shared          shared          shared

              ┌──────────────────────┐
              │      PACKAGES        │
              │ contracts / logger   │
              │ config / errors      │
              └──────────────────────┘

                           │
                           ▼
                    TURBO TASK GRAPH
                           │
                           ▼
                       DOCKER
                           │
                           ▼
                        GHCR
                           │
                           ▼
                       DEPLOYMENT
```

---

## 62. Финальный стандарт

Проект можно считать соответствующим **ED Microservices Monorepo Pattern**, если одновременно выполняются следующие условия:

- monorepo не используется как оправдание монолитной архитектуры;
- каждый microservice имеет чёткий ownership;
- deployment/runtime boundary отделён от source repository boundary;
- внутри сервиса сохраняется направленная архитектура;
- `app` отвечает за composition/runtime;
- `features` отвечают за capabilities;
- `services` предоставляют самостоятельные механизмы;
- `shared` является фундаментом;
- cross-service reuse выделяется в packages только при доказанной необходимости;
- contracts отделены от implementations;
- сервисы не импортируют исходный код друг друга;
- сервисы не используют напрямую чужие databases;
- dependency graph остаётся направленным;
- task graph отделён от runtime graph;
- Docker является deployment boundary, а не архитектурным слоем;
- новый код сначала остаётся локальным;
- extraction выполняется только после появления реальной потребности;
- архитектура может эволюционировать без разрушения существующих boundaries.

---

## 63. Формула паттерна

```text
                    EVOLUTIONARY DESIGN
                           │
                           ▼
                    OWNERSHIP FIRST
                           │
                           ▼
                     CLEAR BOUNDARY
                           │
                           ▼
                   DIRECTED DEPENDENCY
                           │
                           ▼
                    PROVEN REUSE
                           │
                           ▼
                    EXPLICIT CONTRACT
                           │
                           ▼
                 INDEPENDENT RUNTIME
```
