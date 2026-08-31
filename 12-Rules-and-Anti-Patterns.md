# Rules & Anti-Patterns

## 41. Что запрещено

### 41.1 Shared → application

```text
packages/logger
      X
      ↓
apps/orders
```

### 41.2 Service → feature

```text
internal service
      X
      ↓
feature
```

### 41.3 Feature → feature

По умолчанию:

```text
feature A
    X
    ↓
feature B
```

Если такая зависимость становится постоянной, нужно пересмотреть границы.

### 41.4 Microservice → microservice source

```text
orders
   X
   ↓
users/src/*
```

### 41.5 Service → чужая database

```text
orders
   X
   ↓
users DB
```

### 41.6 Global dumping ground

Не создавать без конкретной архитектурной ответственности:

```text
packages/common/
packages/utils/
packages/shared/
packages/misc/
```

---

## 42. Антипаттерн: Monolith Monorepo

Плохая структура:

```text
apps/
└── backend/
    ├── users/
    ├── orders/
    ├── payments/
    └── notifications/
```

если всё работает как единый runtime и модули напрямую импортируют друг друга.

Это может быть **modular monolith**, но не микросервисная архитектура.

Monorepo сам по себе не делает систему микросервисной.

---

## 43. Антипаттерн: Shared Everything

Плохая модель:

```text
packages/shared/
├── database/
├── users/
├── orders/
├── auth/
├── payment/
└── random/
```

В результате:

```text
auth
  ↕
shared
  ↕
users
  ↕
orders
```

возникает скрытая связанность.

Правило:

> **Сначала локализуй ответственность. Потом докажи переиспользуемость.**

---

## 44. Антипаттерн: Common Types

Плохой вариант:

```text
packages/types/
├── User.ts
├── Order.ts
├── Payment.ts
├── Session.ts
└── Everything.ts
```

Тип должен принадлежать своему владельцу.

Возможны:

```text
feature-specific
service-specific
contract-specific
system-wide
```

но не все типы автоматически становятся global types.

---

## 45. Антипаттерн: premature extraction

Плохой процесс:

```text
new code
   ↓
"может пригодиться"
   ↓
packages/common
```

Правильный:

```text
new code
   ↓
local service
   ↓
real reuse appears
   ↓
evaluate extraction
   ↓
package
```

---

## 46. Антипаттерн: техническая классификация

Не следует строить monorepo вокруг:

```text
components/
hooks/
utils/
services/
types/
```

вместо:

```text
apps/
packages/
tooling/
infrastructure/
```

И внутри приложения:

```text
features/
services/
shared/
```

Технические категории допустимы **внутри архитектурной границы**.

---
