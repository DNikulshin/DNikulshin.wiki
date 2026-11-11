# Evolutionary Design Microservices Monorepo Pattern

## PNPM Workspaces + Turborepo

> **Monorepo не является монолитом.**

Практический паттерн проектирования и организации микросервисной системы, в котором единый repository сочетается с самостоятельными runtime/deployment boundaries, Evolutionary Design внутри сервисов и явными contracts между сервисами.

### Рабочий процесс

- [AI в разработке](17-AI-Assisted-Development) — как устроен мой процесс: контуры инструментов, ADR, Definition of Done.
  Принцип: AI предлагает и проверяет, архитектурные решения и финальное ревью — за разработчиком.

### Документация

- [Pattern Overview](01-Pattern-Overview)
- [Monorepo Structure](02-Monorepo-Structure)
- [Service Internal Architecture](03-Service-Internal-Architecture)
- [Runtime Boundaries](04-Runtime-Boundaries)
- [Packages & Contracts](05-Packages-and-Contracts)
- [PNPM Workspaces](06-PNPM-Workspaces)
- [Turborepo](07-Turborepo)
- [Docker & Deployment](08-Docker-and-Deployment)
- [Data Ownership](09-Data-Ownership)
- [Communication & Events](10-Communication-and-Events)
- [Dependency Graphs & Full Model](11-Dependency-Graphs-and-Model)
- [Rules & Anti-Patterns](12-Rules-and-Anti-Patterns)
- [Service Evolution & Extraction](13-Service-Evolution-and-Extraction)
- [Implementation & Migration](14-Implementation-and-Migration)
- [Architecture Smells & Enforcement](15-Smells-and-Architecture-Enforcement)
- [Final Standard & Reference](16-Final-Standard)

### Каноническая формула

```text
Evolutionary Design → Ownership → Boundary
→ Directed Dependency → Proven Reuse
→ Explicit Contract → Independent Runtime
```

> Эта Wiki является разбитой по темам версией полного исходного Pattern v1.0. Содержание секций не сокращалось при декомпозиции.
