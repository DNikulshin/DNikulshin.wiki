# Runtime Boundaries

## 16. Dependency Direction между микросервисами

Нельзя:

```text
orders
  ↓
users source code
```

То есть:

```ts
import { UserService } from '@services/users';
```

не является способом интеграции микросервисов.

Правильно:

```text
orders
   │
   ├── HTTP
   ├── gRPC
   └── Message/Event
   │
   ▼
users
```

Микросервисы не должны использовать исходный код друг друга как внутреннюю библиотеку.

---

## 17. Runtime boundary

```text
┌──────────────┐
│ orders       │
│              │
│ own code     │
│ own runtime  │
│ own config   │
└──────┬───────┘
       │
       │ network
       ▼
┌──────────────┐
│ users        │
│              │
│ own code     │
│ own runtime  │
│ own config   │
└──────────────┘
```

Это позволяет каждому сервису иметь независимый lifecycle.

---
