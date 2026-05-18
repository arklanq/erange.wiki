The `ModularContainer` is a drop-in replacement for `Container` that adds module support: you can split bindings across multiple containers and compose them via `import` / `export`.

```typescript
import { ModularContainer } from 'erange';

const container = new ModularContainer();
```

### Exporting a binding

A binding is private to its container by default. To make it visible to importers, mark it as exported.

Either via the binding-DSL chain:

```typescript
container.bind('SERVER_PORT').toInstance(3000).export();
```

…or imperatively, after the binding has been created:

```typescript
container.bind('SERVER_PORT').toInstance(3000);
container.export('SERVER_PORT');
```

### Importing another container

Once another container exposes some bindings, you can import it into yours. Resolution falls back to imported containers when a token isn't found locally.

```typescript
const networkModule = new ModularContainer();
networkModule.bind('SERVER_PORT').toInstance(3000).export();

const app = new ModularContainer();
app.import(networkModule);

app.resolve<number>('SERVER_PORT'); // 3000
```

> ⚠️ Duplicate tokens between the parent and an imported container raise `ModularContainerImportException` at import time (scoped bindings may surface duplicates later, at resolution time).

---

<br />
<p align="right">
  <a href="https://github.com/arklanq/erange/wiki/Custom-scope-%7C-In%E2%80%90depth-explanation">
    <img src="https://img.shields.io/badge/next-1769aa?style=for-the-badge" height="32">
  </a>
</p>
