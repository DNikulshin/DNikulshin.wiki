# Monorepo Structure

```text
repository/
├── apps/
│   ├── gateway/
│   ├── auth/
│   ├── users/
│   └── orders/
├── packages/
│   ├── contracts/
│   ├── config/
│   ├── logger/
│   ├── errors/
│   └── observability/
├── tooling/
├── infrastructure/
├── .github/workflows/
├── package.json
├── pnpm-workspace.yaml
├── pnpm-lock.yaml
└── turbo.json
```

`apps` — deployable applications.

`packages` — доказанно общий код.

`tooling` — repository-level tooling.

`infrastructure` — Docker/Compose/Kubernetes и delivery artifacts.

Не создавайте всю структуру заранее. Каталог должен отражать архитектурную ответственность.
