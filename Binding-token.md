:one: Binding a [Token](https://github.com/arklanq/erange/wiki/Glossary) is the first (and mandatory) step in the process of binding creation.

By binding the [Token](https://github.com/arklanq/erange/wiki/Glossary) we are creating the new [Binding](https://github.com/arklanq/erange/wiki/Glossary), like a key-value pair in a "map". To make a new Binding we will use the `.bind(...)` method which is available on an instance of the container.

Simply call the `.bind(...)` method on the container and provide an appropriate [Token](https://github.com/arklanq/erange/wiki/Glossary). 

```typescript
import {container} from 'erange';

// Token can be a class (class name will be used)
container.bind(Store);
// ... string
container.bind('SERVER_PORT');
// ... number
container.bind(2);
// ... or symbol
const metadataSymbol = Symbol('METADATA_ANCHOR');
container.bind(metadataSymbol);
```

ℹ️ If you abandon the binding process at this step the container will deduct some reasonable defaults:

* If the token is a string, number, or symbol, an [Instance provider](https://github.com/arklanq/erange/wiki/Glossary) will be created automatically, storing the same value as the token represents.
* If the token is a class, a [Class provider](https://github.com/arklanq/erange/wiki/Glossary) will be created.

➡️ Once you have created a binding with the token, it is time to apply the appropriate provider. Hop on the next page to see how.

<br />

> We commonly refer to the `.bind(...)` method and all subsequent methods as 'directives'.

> By using the directives you are taking advantage of the so-called "Binding DSL", another buzzy word 😀.

<br />
<p align="right">
  <a href="https://github.com/arklanq/erange/wiki/Applying-provider">
    <img src="https://img.shields.io/badge/next-1769aa?style=for-the-badge" height="32">
  </a>
</p>