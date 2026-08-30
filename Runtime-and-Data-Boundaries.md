# Runtime & Data Boundaries

Каждый сервис должен иметь самостоятельную runtime/deployment boundary.

```text
auth   → Auth DB
users  → Users DB
orders → Orders DB
```

Запрещено:

```text
orders → users DB
orders → users/src/*
```

Правильно:

```text
orders → API/events → users
```

Docker может создавать отдельные images:

```text
auth
users
orders
gateway
```

Сервис владеет своим кодом, business rules, API и данными.
