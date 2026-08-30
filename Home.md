# Evolutionary Design Microservices Monorepo Pattern

## PNPM Workspaces + Turborepo

> **Monorepo не является монолитом.**

Практический паттерн организации микросервисной системы: единый repository, самостоятельные runtime/deployment boundaries, Evolutionary Design внутри сервисов и явные contracts между сервисами.

### Start here

- [Pattern Overview](Pattern-Overview)
- [Architecture](Architecture)
- [Monorepo Structure](Monorepo-Structure)
- [Service Internal Architecture](Service-Internal-Architecture)
- [Dependency Rules](Dependency-Rules)
- [PNPM Workspaces](PNPM-Workspaces)
- [Turborepo](Turborepo)
- [Contracts & Communication](Contracts-and-Communication)
- [Runtime & Data Boundaries](Runtime-and-Data-Boundaries)
- [Evolution & Extraction](Evolution-and-Extraction)
- [Anti-Patterns](Anti-Patterns)
- [Implementation Guide](Implementation-Guide)
- [Architecture Checklist](Architecture-Checklist)
- [Glossary](Glossary)

### Формула

```text
Evolutionary Design → Ownership → Boundary
→ Directed Dependency → Proven Reuse
→ Explicit Contract → Independent Runtime
```
