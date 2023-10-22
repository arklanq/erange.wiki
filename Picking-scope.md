Call `.InScope(...)` method, providing the appropriate scope value.

* Transient scope - a new value will be created with each resolve (like a new class will be instantiated for each resolution);
* Singleton scope - each resolve will return the same value across the container (will be cached forever);
* Custom scope - coming soon**.

```typescript
import {container, Scope} from 'erange';

container.bind(Store).toClass(Store).inScope(Scope.SINGLETON);
```

<br />
<p align="right">
  <a href="https://github.com/arklanq/erange/wiki/Instant-resolution">
    <img src="https://img.shields.io/badge/next-1769aa?style=for-the-badge" height="32">
  </a>
</p>