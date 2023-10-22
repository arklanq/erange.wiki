There are two types of [Containers](https://github.com/arklanq/erange/wiki/Glossary) you can work with:
* Global, shared instance - accessible via `import {container} from 'erange'` import, doesn't require any configuration, works out of the box, but it is shared with all applications and libraries that may also use it.

First grab the instance of the container, custom instance, or the global one. For the sake of clarity in this guide, we will use the global one, but the same patterns apply also to custom container instances.

```typescript
import {container} from 'erange';
```