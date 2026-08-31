# Service Evolution & Extraction

## 47. Как определить новый microservice

Не следует создавать новый сервис только потому, что появился новый каталог.

Нужно определить:

1. Есть ли самостоятельная responsibility?
2. Есть ли собственный business capability?
3. Нужен ли отдельный lifecycle?
4. Нужна ли независимая масштабируемость?
5. Есть ли собственный data ownership?
6. Нужен ли отдельный deployment boundary?
7. Имеет ли сервис чёткий контракт?

Если ответов недостаточно, возможно, это пока feature или module внутри существующего сервиса.

---

## 48. Microservice должен иметь ownership

Каноническая модель:

```text
Auth Service
    owns
    ├── authentication
    ├── authorization
    ├── auth API
    └── auth data
```

```text
Order Service
    owns
    ├── order lifecycle
    ├── order API
    └── order data
```

Ownership важнее физического расположения файлов.

---

## 49. Evolutionary Service Extraction

Начало:

```text
apps/backend/
└── features/orders/
```

Появляется самостоятельная capability.

Затем:

```text
apps/orders/
```

Появляется отдельный runtime.

После этого:

```text
orders
   │
   ▼
orders DB
```

и:

```text
orders API
```

Таким образом:

```text
module
   ↓
feature
   ↓
service
   ↓
microservice
```

Это применение **Evolutionary Design на уровне распределённой системы**.

---

## 50. Не нужно начинать с 20 микросервисов

Можно начать:

```text
apps/
└── backend/
```

или:

```text
apps/
├── api/
└── web/
```

а затем выделять самостоятельные runtime boundaries по мере появления реальных требований.

Принцип:

> **Architecture evolves with the system.**

---
