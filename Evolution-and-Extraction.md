# Evolution & Extraction

Архитектура развивается вместе с системой.

```text
module → feature → service → microservice
```

Выделять microservice имеет смысл при наличии:

1. самостоятельной responsibility;
2. business capability;
3. ownership;
4. runtime/deployment необходимости;
5. data ownership;
6. explicit contract.

Shared code сначала остаётся локальным:

```text
apps/orders/src/shared/lib/foo.ts
```

После доказанного reuse может стать:

```text
packages/foo/
```

> Local first → Reuse second → Extract only when justified.
