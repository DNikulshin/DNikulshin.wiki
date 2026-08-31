# Data Ownership

## 31. Database ownership

Микросервис должен владеть своими данными.

Каноническая модель:

```text
auth
 │
 ▼
Auth DB

users
 │
 ▼
Users DB

orders
 │
 ▼
Orders DB
```

Сервис не должен напрямую читать или изменять таблицы другого сервиса.

Нежелательно:

```text
orders
  └──────► users_db.users
```

Правильная модель:

```text
orders
   │
   ├── API
   │
   └── events
        │
        ▼
      users
```

---

## 32. Data ownership как архитектурная граница

```text
Service owns:
    code
    business rules
    API
    data
```

Другой сервис получает необходимую информацию через контракт.

Это уменьшает скрытые coupling points.

---
