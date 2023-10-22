Binding a [Provider](https://github.com/arklanq/erange/wiki/Glossary) is the second (and optional) step in the process of binding creation.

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

Calls a factory function on demand and returns a resulting value;

```typescript
container.bind(Store).toFactory(() => new Store());
```

* `.toAlias(...)` - applies [Alias provider](https://github.com/arklanq/erange/wiki/Glossary).

Simply an alias to another [Token](https://github.com/arklanq/erange/wiki/Glossary).

```typescript
container.bind(Store).toAlias('GLOBAL_STORE');
```

ℹ️ If you abandon the binding process at this step the container will deduct some reasonable defaults:

* If the provider is a [Class provider](https://github.com/arklanq/erange/wiki/Glossary) or [Factory provider](https://github.com/arklanq/erange/wiki/Glossary), the [Transient scope](https://github.com/arklanq/erange/wiki/Glossary) will be chosen.
* If the provider is an [Instance provider](https://github.com/arklanq/erange/wiki/Glossary) or [Alias provider](https://github.com/arklanq/erange/wiki/Glossary), the [Singleton scope](https://github.com/arklanq/erange/wiki/Glossary) will be chosen. In fact, it doesn't make sense to choose different scope for this kind of providers.

➡️ Once you have created a binding with the token, it is time to apply the appropriate provider. Hop on the next page to see how.

<br />
<p align="right">
  <a href="https://github.com/arklanq/erange/wiki/.toClass(...)">
    <img src="https://img.shields.io/badge/next-1769aa?style=for-the-badge" height="32">
  </a>
</p>