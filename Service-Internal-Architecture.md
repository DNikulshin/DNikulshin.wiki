# Service Internal Architecture

```text
apps/orders/
├── src/
│   ├── app/
│   ├── features/
│   ├── services/
│   └── shared/
├── tests/
├── Dockerfile
└── package.json
```

## app

Bootstrap, composition, transport entrypoints, middleware, lifecycle и configuration wiring.

## features

Законченные business capabilities:

```text
features/
├── order-creation/
├── order-cancellation/
└── order-history/
```

## services

Самостоятельные механизмы внутри одного сервиса:

```text
services/
├── payment/
├── notification/
└── storage/
```

## shared

Локальный фундамент сервиса. `shared` не знает о `features` и `services`.

## Направление

```text
app → features → services → shared
```
