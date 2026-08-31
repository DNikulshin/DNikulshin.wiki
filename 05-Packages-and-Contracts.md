# Packages & Contracts

## 18. `packages`

`packages` содержит код, который **доказанно является общим**.

Например:

```text
packages/
├── contracts/
├── logger/
├── errors/
├── config/
└── observability/
```

`packages` не является глобальной свалкой shared-кода.

Правило:

```text
service-local
      │
      │ proven reuse
      ▼
workspace package
```

---

## 19. Когда код переносится из сервиса в package

Начинаем:

```text
apps/orders/src/shared/lib/foo.ts
```

Позже обнаруживаем:

```text
orders → foo
users  → foo
auth   → foo
```

и `foo` действительно не содержит service-specific semantics.

Тогда:

```text
apps/orders/src/shared/lib/foo.ts
```

может эволюционировать в:

```text
packages/foo/
```

Это результат доказанной потребности, а не обязательный рефакторинг.

---

## 20. `contracts`

Особое место занимают contracts:

```text
packages/contracts/
├── auth/
├── users/
├── orders/
└── events/
```

Contracts могут описывать:

```text
HTTP API
DTO
events
message schemas
validation schemas
protocol definitions
```

Но contracts не должны содержать implementation.

Плохо:

```text
packages/contracts/
└── UserService.ts
```

Хорошо:

```text
packages/contracts/
└── users/
    └── user-created.ts
```

Например:

```ts
export interface UserCreatedEvent {
  userId: string;
  email: string;
  createdAt: string;
}
```

---

## 21. Contract ≠ shared business logic

Различаем:

```text
Contract
```

и:

```text
Business implementation
```

Contract говорит:

```text
что сервис предоставляет
```

Implementation говорит:

```text
как сервис это делает
```

Поэтому:

```text
packages/contracts
```

может быть общим.

Но:

```text
apps/users/src/features/user-creation
```

остаётся владельцем реализации.

---

## 22. Публичные API packages

Workspace package должен иметь явную public boundary.

Например:

```text
packages/contracts/
├── index.ts
├── auth/
├── users/
└── orders/
```

Внешний код:

```ts
import { UserCreatedEvent } from '@repo/contracts';
```

а не:

```ts
import { UserCreatedEvent } from '@repo/contracts/users/events/user-created';
```

Публичная граница позволяет менять внутреннюю структуру package без изменения всех consumers.

---
