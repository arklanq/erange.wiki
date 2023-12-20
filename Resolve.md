The easiest and straightforward way to get values from the container (indirectly via pre-configured bindings) is to use the container's `.resolve(..)` method.

```typescript
// We have to instruct typescript on the output type of the `.resolve()` method.
const port = container.resolve<number>('SERVER_PORT');

// Resolve value bound via symbol (configSymbol)
const config = container.resolve<Config>(configSymbol);

// If you are resolving a class instance that is bound via the class itself (class name) you don't have to instruct typescript additionally on the output type.
const store: Store = container.resolve(Store);

// Resolve value using the custom context
const user = container.resolve<User>('USER', request);
```

<br/>

➡️ But what if you want to resolve a value instantly, right after it is bound to the container? Have a look at the next page.

<br />
<p align="right">
  <a href="https://github.com/arklanq/erange/wiki/Bind-&-resolve">
    <img src="https://img.shields.io/badge/next-1769aa?style=for-the-badge" height="32">
  </a>
</p>