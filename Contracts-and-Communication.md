# Contracts & Communication

Contract описывает внешний интерфейс сервиса:

- HTTP API;
- gRPC;
- DTO;
- event/message schema;
- validation schema.

```text
packages/contracts/
├── auth/
├── users/
├── orders/
└── events/
```

Contract не должен содержать implementation.

```text
orders ──HTTP/gRPC──→ users

orders ──OrderCreated──→ Broker ──→ notifications
```

Event описывает факт (`OrderCreated`), а не внутренний метод реализации.
