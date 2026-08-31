# Architecture Smells & Enforcement

## 53. Architecture Smells

### Большой `shared`

```text
packages/shared/
```

становится самым большим package.

Это сигнал пересмотреть ownership.

### Большой service

```text
apps/backend/
```

содержит сотни несвязанных capabilities.

Возможно, необходимо выделить boundaries.

### Слишком много microservices

```text
apps/
├── get-user/
├── create-user/
├── update-user/
├── delete-user/
...
```

Это может означать, что deployment boundary был ошибочно принят за business capability.

### Cross-service imports

```text
orders → users/src
```

сигнал нарушения runtime boundary.

### Shared business logic

```text
packages/shared/business/
```

часто является признаком неправильного ownership.

---

## 54. Проверяемость архитектуры

Паттерн должен быть **проверяемым автоматически**.

Можно проверять:

```text
shared не импортирует features
shared не импортирует services

service не импортирует feature

feature не импортирует internal другой feature

package не импортирует apps

microservice не импортирует source другого microservice

cycles отсутствуют
```

Это может контролироваться через:

- ESLint;
- TypeScript;
- dependency-cruiser;
- custom scripts;
- CI;
- Turborepo;
- package-level restrictions.

---

## 55. Architecture Decision Tree

При появлении нового кода:

```text
                         NEW CODE
                            │
                            ▼
                  Это отдельный runtime?
                       /          \
                     да            нет
                     │              │
                     ▼              ▼
                   apps       Это часть feature?
                                  /       \
                                да         нет
                                │           │
                                ▼           ▼
                            feature     Independent
                                       mechanism?
                                         /    \
                                       да      нет
                                       │        │
                                       ▼        ▼
                                    service   shared
```

При появлении нового package:

```text
                 NEW SHARED CODE
                        │
                        ▼
              Используется >1 owner?
                   /          \
                 нет           да
                 │              │
                 ▼              ▼
               local       Is it truly
                            generic?
                            /     \
                          нет       да
                          │          │
                          ▼          ▼
                        local     package
```

---

## 56. Как принимать решение о выделении microservice

```text
                    Capability
                        │
                        ▼
                Самостоятельный
                   ownership?
                   /          \
                 нет           да
                 │              │
                 ▼              ▼
              feature       Нужен отдельный
                            runtime boundary?
                              /        \
                            нет         да
                            │            │
                            ▼            ▼
                       существующий   microservice
                         service
```

---
