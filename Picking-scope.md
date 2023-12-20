:three: Picking a [Scope](https://github.com/arklanq/erange/wiki/Glossary) is the third (and optional) step in the process of binding creation.

Call follow-up `.in(...)` method, providing the appropriate [Scope](https://github.com/arklanq/erange/wiki/Glossary) enum value.

<br/>

* `.in(Scope.SINGLETON)` - apply [Singleton scope](https://github.com/arklanq/erange/wiki/Glossary). This is the default scope, if not provided explicitly.

Each resolution will return the same value, always, across the container (will be cached forever).

```typescript
import {container, Scope} from 'erange';

// ✅ A new class instance will be created ONCE, CACHED, and returned for each subsequent resolve.
container.bind(Store).toClass(Store).in(Scope.SINGLETON);

// ✅ Factory function will be run ONCE, its result will be CACHED and returned for each subsequent resolve.
container.bind(Store).toClass(() => new Store()).in(Scope.SINGLETON);

// ✅ Defined value will be stored in the cache and returned for each subsequent resolve.
container.bind(Store).toInstance(new Store()).in(Scope.SINGLETON);

// ✅ Instruct resolution algorithm to look for value under different token. This instruction is saved forever in the cache.
container.bind(Store).toAlias('STORE').in(Scope.SINGLETON);
```

<br/>

* `.in(Scope.TRANSIENT)` - apply [Transient scope](https://github.com/arklanq/erange/wiki/Glossary).

Each resolution will produce a new value.

```typescript
import {container, Scope} from 'erange';

// ✅ A new class instance will be created FOR EACH resolve.
container.bind(Store).toClass(Store).in(Scope.TRANSIENT);

// ✅ Factory function will be run EACH TIME we want to resolve the `Store` class.
container.bind(Store).toClass(() => new Store()).in(Scope.TRANSIENT);

// ❌ Invalid logic, this configuration has no effect. Transient scope has nothing to do with static values.
container.bind(Store).toInstance(new Store()).in(Scope.TRANSIENT);

// ❌ Invalid logic, this configuration has no effect. Transient scope has nothing to do with aliases.
container.bind(Store).toAlias('STORE').in(Scope.TRANSIENT);
```

<br/>

* `.in(anchor)` - apply [Custom scope](https://github.com/arklanq/erange/wiki/Glossary).

Each resolution will return the same value for the same anchor (will be cached for the lifespan of an anchor).

```typescript
import {container} from 'erange';
import express from 'express';

// Define what will be the anchor, in our case it will be express app
let app = express();

// Setup custom scope binding, using `app` as a custom scope's anchor
container.bind('APP_PORT').toInstance(3000).in(app);

// Resolve the value using the anchor
// Second argument is mandatory here to resolve value for custom scope instead of globally
/* ✅ */ console.log( container.resolve('APP_PORT', app) ); // 3000

// Once you lose access to the anchor you are not able to resolve the value
app = null;
/* ❌ */ console.log( container.resolve('APP_PORT', app) ); // BindingResolutionException !

// If there are no more references to the anchor (express app in our case), the container will erase bindings and purge values associated with the no longer accessible anchor.
// Magic! How does it work? See https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WeakMap

```

> **1** | Any object (not null), function, and symbol are considered to be valid anchors for custom scope.

> **2** | Since the concept of custom scopes is non-trivial, we will discuss it in a dedicated section on [Custom scope | In‐depth explanation](https://github.com/arklanq/erange/wiki/Custom-scope-%7C-In%E2%80%90depth-explanation).

<br/>

ℹ️ Wohooo, the binding is created!

➡️ You've taught the container how to create and manage values; now it's time to put them to use. Please proceed to the 'Resolution' section.

<br />
<p align="right">
  <a href="https://github.com/arklanq/erange/wiki/Resolution">
    <img src="https://img.shields.io/badge/next-1769aa?style=for-the-badge" height="32">
  </a>
</p>