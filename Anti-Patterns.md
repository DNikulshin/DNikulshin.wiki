# Anti-Patterns

## Monolith Monorepo

Если все модули работают как один runtime и напрямую импортируют друг друга — это modular monolith, а не microservices.

## Shared Everything

```text
packages/shared/
├── users/
├── orders/
├── auth/
└── random/
```

Создаёт скрытую связанность.

## Cross-service source import

```text
orders → users/src/*
```

Нарушает runtime boundary.

## Cross-service database

```text
orders → users DB
```

Нарушает data ownership.

## Premature extraction

Не переносить код в `packages/common` только потому, что он «может пригодиться».

## Technical folders as architecture

Не строить систему только вокруг `components/`, `hooks/`, `utils/`, `types/`. Сначала определяется responsibility boundary.
