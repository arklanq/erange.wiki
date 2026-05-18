There are two types of [Containers](https://github.com/arklanq/erange/wiki/Glossary) you can work with:

* **`Container`** — the basic container, suitable for the majority of applications.

```typescript
import { Container } from 'erange';

const container = new Container();
```

* **`ModularContainer`** — extends `Container` with module support (import/export between containers). See the dedicated [Modular container](https://github.com/arklanq/erange/wiki/Modular-container) page.

```typescript
import { ModularContainer } from 'erange';

const container = new ModularContainer();
```

> ℹ️ Erange no longer ships a global `container` singleton — you create the instance yourself, once, and pass it around as needed. From this page on, all examples assume `container` is already available in scope.

<br/>

➡️ Once you know how to acquire an instance of the container, let's proceed to the binding logic (next page).

---

<br />
<p align="right">
  <a href="https://github.com/arklanq/erange/wiki/Binding-token">
    <img src="https://img.shields.io/badge/next-1769aa?style=for-the-badge" height="32">
  </a>
</p>
