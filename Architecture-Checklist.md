# Architecture Checklist

## Repository

- [ ] Monorepo не является скрытым монолитом.
- [ ] `apps`, `packages`, `tooling`, `infrastructure` имеют ясную ответственность.
- [ ] `packages` не зависят от `apps`.

## Services

- [ ] Есть ownership.
- [ ] Есть runtime boundary.
- [ ] Нет cross-service source imports.
- [ ] Нет прямого доступа к чужой DB.
- [ ] Есть explicit contracts.

## ED

- [ ] `app` — composition/runtime.
- [ ] `features` — capabilities.
- [ ] `services` не зависят от features.
- [ ] `shared` не зависит от features/services.

## Evolution

- [ ] Code сначала локальный.
- [ ] Reuse доказан перед extraction.
- [ ] Microservice выделяется при самостоятельном ownership.
