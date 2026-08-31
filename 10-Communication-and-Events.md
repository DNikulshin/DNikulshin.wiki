# Communication & Events

## 33. Межсервисное взаимодействие

Возможны различные transport mechanisms:

```text
Service A
    │
    ├── HTTP
    ├── gRPC
    └── Message Broker
            │
            ▼
        Service B
```

Конкретный транспорт не является главным элементом паттерна.

Главное:

> **Граница взаимодействия должна быть явной.**

---

## 34. Synchronous communication

Например:

```text
orders
   │
   │ GET /users/:id
   ▼
users
```

Преимущество:

- простой request/response;
- непосредственный результат операции.

Недостаток:

- runtime coupling;
- зависимость доступности;
- latency propagation.

---

## 35. Asynchronous communication

Например:

```text
orders
   │
   │ OrderCreated
   ▼
Message Broker
   │
   ├──────► notifications
   │
   └──────► analytics
```

Это уменьшает непосредственную runtime связанность между consumers.

---

## 36. Events

Event должен описывать факт:

```text
UserCreated
OrderCreated
PaymentCompleted
```

а не внутренний метод класса:

```text
executeUserInternalProcess
```

Событие представляет **контракт**, а не implementation detail.

---
