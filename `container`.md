There are two types of [Containers](https://github.com/arklanq/erange/wiki/Glossary) you can work with:

* Global, shared instance - accessible globally, doesn't require any configuration, works out of the box, but it is shared with all other applications and libraries that may also use it alongside.

```typescript
import {container} from 'erange';
```

* Custom instance - created manually, managed by the developer, more customizable, allows usage with experimental `unstable_useNewDecoratorsSyntax` option\*.

```typescript
import {Container} from 'erange';

const customContainer = new Container({...options});
```

---

\* The `unstable_useNewDecoratorsSyntax` option is not documented right now as it is a very experimental feature now.