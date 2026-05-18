:two: Applying a [Provider](https://github.com/arklanq/erange/wiki/Glossary) is the second (and optional) step in the process of binding creation.

Simply invoke the next method on the chain returned by the `.bind(...)` directive. There are four methods available to bind a provider that follow the common semantic `.to_____(...)`:

* `.toClass(...)` - applies [Class provider](https://github.com/arklanq/erange/wiki/Glossary).

Given a class, instantiates it and returns the resulting instance;

```typescript
container.bind(Store).toClass(Store);
```

* `.toInstance(...)` - applies [Instance provider](https://github.com/arklanq/erange/wiki/Glossary).

Holds a static value that will be cached and reused on resolution;

```typescript
container.bind(Store).toInstance(new Store());
```

* `.toFactory(...)` - applies [Factory provider](https://github.com/arklanq/erange/wiki/Glossary).

Calls a factory on demand and returns the resulting value. The factory may be either a function or a class with a `create()` method.

##### Function factory

The simplest form. The function receives the container as its only argument and returns the value:

```typescript
container.bind(Store).toFactory((container) => new Store());
```

##### Class factory

Useful when the factory needs its own dependencies or internal state. Implement the `ClassFactory<V>` interface — a class with a single `create(): V` method. The container instantiates the factory once and reuses it, passing itself to the factory's constructor so the factory can resolve whatever it needs.

```typescript
import { Container, type ClassFactory } from 'erange';

class StoreFactory implements ClassFactory<Store> {
  private readonly logger: Logger;
  private readonly config: StoreConfig;

  public constructor(container: Container) {
    this.logger = container.resolve<Logger>('LOGGER');
    this.config = container.resolve<StoreConfig>('STORE_CONFIG');
  }

  public create(): Store {
    this.logger.info('Creating a Store');
    return new Store(this.config);
  }
}

container.bind(Store).toFactory(StoreFactory);
```

* `.toAlias(...)` - applies [Alias provider](https://github.com/arklanq/erange/wiki/Glossary).

Simply an alias to another [Token](https://github.com/arklanq/erange/wiki/Glossary).

```typescript
container.bind(Store).toAlias('GLOBAL_STORE');
```

ℹ️ If you abandon the binding process at this step the container will deduct some reasonable defaults:

* [Singleton scope](https://github.com/arklanq/erange/wiki/Glossary) will be applied as a default scope.

➡️ You have already created a binding with a token and applied chosen provider. It's time to pick a scope, see the next page.

<br />
<p align="right">
  <a href="https://github.com/arklanq/erange/wiki/Picking-scope">
    <img src="https://img.shields.io/badge/next-1769aa?style=for-the-badge" height="32">
  </a>
</p>
