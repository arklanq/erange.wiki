:three: Picking a [Scope](https://github.com/arklanq/erange/wiki/Glossary) is the third (and optional) step in the process of binding creation.

Call follow-up `.inScope(...)` method, providing the appropriate [Scope](https://github.com/arklanq/erange/wiki/Glossary) enum value.

<br/>

* `.inScope(Scope.TRANSIENT)` - picks [Transient scope](https://github.com/arklanq/erange/wiki/Glossary).

A new value will be created with each resolve (like a new class will be instantiated for each resolution).

```typescript
import {container, Scope} from 'erange';

// ✅ A new class instance will be created FOR EACH resolve.
container.bind(Store).toClass(Store).inScope(Scope.TRANSIENT);

// ✅ Factory function will be run EACH TIME we want to resolve the `Store` class.
container.bind(Store).toClass(() => new Store()).inScope(Scope.TRANSIENT);

// ❌ Invalid logic, this configuration has no effect. Transient scope has nothing to do with static values.
container.bind(Store).toInstance(new Store()).inScope(Scope.TRANSIENT);

// ❌ Invalid logic, this configuration has no effect. Transient scope has nothing to do with aliases.
container.bind(Store).toAlias('STORE').inScope(Scope.TRANSIENT);
```

<br/>

* `.inScope(Scope.SINGLETON)` - picks [Singleton scope](https://github.com/arklanq/erange/wiki/Glossary).

Each resolve will return the same value across the container (will be cached forever);

```typescript
import {container, Scope} from 'erange';

// ✅ A new class instance will be created ONCE, CACHED, and returned for each subsequent resolve.
container.bind(Store).toClass(Store).inScope(Scope.SINGLETON);

// ✅ Factory function will be run ONCE, its result will be CACHED and returned for each subsequent resolve.
container.bind(Store).toClass(() => new Store()).inScope(Scope.SINGLETON);

// ✅ Defined value will be stored in the cache and returned for each subsequent resolve.
container.bind(Store).toInstance(new Store()).inScope(Scope.SINGLETON);

// ✅ Instruct resolution algorithm to look for value under different token. This instruction is saved forever in the cache.
container.bind(Store).toAlias('STORE').inScope(Scope.SINGLETON);
```

<br/>

* `.inScope(customObject)` - picks [Custom scope](https://github.com/arklanq/erange/wiki/Glossary).

Coming soon.

```typescript
¯\_(ツ)_/¯
```

<br/>

ℹ️ Wohooo, the binding is created!

➡️ You've taught the container how to create and manage values; now it's time to finally put them to use. Please proceed to the 'Resolution' section.

<br />
<p align="right">
  <a href="https://github.com/arklanq/erange/wiki/Resolution">
    <img src="https://img.shields.io/badge/next-1769aa?style=for-the-badge" height="32">
  </a>
</p>