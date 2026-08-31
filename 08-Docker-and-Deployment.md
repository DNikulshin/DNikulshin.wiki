# Docker & Deployment

## 29. Docker boundary

Каждый microservice получает собственный image:

```text
apps/
├── auth/Dockerfile
├── users/Dockerfile
├── orders/Dockerfile
└── gateway/Dockerfile
```

Например:

```text
GHCR
│
├── auth:1.0.0
├── users:1.0.0
├── orders:1.0.0
└── gateway:1.0.0
```

Docker реализует:

> **runtime isolation and delivery boundary.**

---

## 30. Deployment independence

Изменение:

```text
apps/orders
```

не должно автоматически означать необходимость нового runtime процесса:

```text
auth
users
```

Если dependency graph и release policy это позволяют:

```text
orders
   │
   ▼
orders image
   │
   ▼
deploy orders
```

остальные сервисы остаются неизменными.

---
