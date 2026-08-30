# Architecture

```text
                         SYSTEM
                           │
                       MONOREPO
                           │
              ┌────────────┴────────────┐
              ▼                         ▼
            apps                    packages
              │
              ▼
        microservices
              │
              ▼
        ED architecture
              │
      ┌───────┼────────┐
      ▼       ▼        ▼
     app   features  services
                       │
                       ▼
                     shared
```

## Три graph

```text
PNPM       → source/dependency graph
Turborepo  → task graph
Runtime    → HTTP/gRPC/events graph
```

Их нельзя смешивать.

## Runtime

```text
Gateway → Auth
        → Users
        → Orders

Auth   → Auth DB
Users  → Users DB
Orders → Orders DB
```
