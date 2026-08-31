# Monorepo Structure

## 5. Каноническая структура monorepo

Базовый reference tree:

```text
repository/
│
├── apps/
│   ├── gateway/
│   ├── auth/
│   ├── users/
│   ├── orders/
│   └── notifications/
│
├── packages/
│   ├── contracts/
│   ├── config/
│   ├── logger/
│   ├── errors/
│   └── observability/
│
├── tooling/
│   ├── eslint/
│   ├── prettier/
│   └── typescript/
│
├── infrastructure/
│   ├── docker/
│   ├── compose/
│   └── k8s/
│
├── .github/
│   └── workflows/
│
├── package.json
├── pnpm-workspace.yaml
├── pnpm-lock.yaml
└── turbo.json
```

Необязательно создавать всю структуру заранее.

Структура должна **эволюционировать вместе с реальными потребностями**.

---

## 6. `apps`

`apps` содержит самостоятельные application/deployment units.

Например:

```text
apps/
├── gateway/
├── auth/
├── users/
└── orders/
```

Каждый каталог представляет отдельный сервис:

```text
apps/auth
apps/users
apps/orders
```

Каждый сервис должен иметь собственный:

```text
package.json
tsconfig.json
Dockerfile
runtime configuration
entrypoint
tests
```

Сервис может независимо:

- запускаться;
- тестироваться;
- собираться;
- контейнеризироваться;
- деплоиться;
- масштабироваться.

---

## 7. Microservice ≠ package

`packages/logger`:

```text
reusable library
```

`apps/orders`:

```text
deployable application
```

Поэтому:

```text
packages/logger
```

не является микросервисом.

А:

```text
apps/orders
```

является потенциально самостоятельной runtime-единицей.

---
