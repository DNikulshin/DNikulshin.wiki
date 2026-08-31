# Service Internal Architecture

## 8. Внутренняя структура микросервиса

Каждый сервис может использовать ED:

```text
apps/orders/
│
├── src/
│   ├── app/
│   ├── features/
│   ├── services/
│   └── shared/
│
├── tests/
│
├── Dockerfile
├── package.json
├── tsconfig.json
└── .env.example
```

Например:

```text
apps/orders/
└── src/
    ├── app/
    │
    ├── features/
    │   ├── order-creation/
    │   ├── order-cancellation/
    │   └── order-history/
    │
    ├── services/
    │   ├── payment/
    │   └── notification/
    │
    └── shared/
        ├── lib/
        ├── config/
        └── domain/
```

Таким образом исходная модель:

```text
app
features
services
shared
```

становится **внутренним стандартом каждого сервиса**.

---

## 9. `app` внутри микросервиса

`app` является runtime/composition layer.

Он отвечает за:

- bootstrap;
- dependency composition;
- runtime adapters;
- transport entrypoints;
- middleware;
- lifecycle;
- configuration wiring.

Принцип:

> **`app` подключает функциональность, но не владеет реализацией бизнес-функциональности.**

Например:

```text
app/
├── main.ts
├── router.ts
├── providers.ts
└── bootstrap.ts
```

---

## 10. `features`

`feature` — законченная capability или business operation.

Например:

```text
features/
├── user-registration/
├── password-reset/
├── order-creation/
├── order-cancellation/
└── payment-processing/
```

Feature определяется как самостоятельный кусок функциональности с законченным пользовательским или бизнес-смыслом.

---

## 11. Структура feature

Минимальная feature:

```text
features/order-creation/
└── index.ts
```

По мере роста:

```text
features/order-creation/
├── index.ts
├── _api.ts
├── ui/
├── model/
├── lib/
└── __tests__/
```

Не следует создавать все каталоги заранее.

Правило:

> **Local first → Reuse second → Extract only when justified.**

---

## 12. `services` внутри микросервиса

Необходимо различать два понятия:

```text
Microservice
    ↓
apps/orders
```

и:

```text
Internal service
    ↓
apps/orders/src/services/payment
```

Internal service — самостоятельный механизм **внутри конкретного микросервиса**.

Например:

```text
services/
├── payment/
├── notification/
└── storage/
```

Он может использоваться несколькими features одного сервиса.

---

## 13. Feature → service

Допустимое направление:

```text
feature
   │
   ▼
service
   │
   ▼
shared
```

Например:

```text
order-creation
      │
      ▼
payment-service
      │
      ▼
shared
```

Service не должен зависеть от feature.

---

## 14. `shared`

`shared` остаётся фундаментом **конкретного сервиса**.

Например:

```text
shared/
├── lib/
├── config/
├── api/
└── domain/
```

Он не должен знать о:

```text
features/
services/
```

То есть:

```text
shared → feature
shared → service
```

запрещено.

---

## 15. Dependency Direction внутри сервиса

Каноническая модель:

```text
                app
                 │
                 ▼
             features
                 │
                 ▼
              services
                 │
                 ▼
               shared
```

Матрица:

| From | Allowed |
|---|---|
| `app` | `features`, `services`, `shared` |
| `features` | `services`, `shared` |
| `services` | `shared` |
| `shared` | external libraries / own shared layer |

Запрещается:

```text
shared → features
shared → services
services → features
```

И по умолчанию:

```text
feature A → feature B
```

не допускается.

---
