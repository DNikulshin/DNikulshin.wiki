# Dependency Rules

## Allowed

```text
app       → features, services, shared
features  → services, shared
services  → shared
shared    → external libraries
apps      → packages
```

## Forbidden

```text
shared → features
shared → services
services → features
packages → apps
orders → users/src/*
orders → users DB
```

По умолчанию feature A не импортирует feature B.

Межсервисная связь выполняется через API, gRPC или events.
