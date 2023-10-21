The Erange container is responsible for creating, storing, as well as managing the life cycle of the values we store in it. However, before the container can do this, we need to instruct it how to do it. Here comes the binding logic.

When you add a new binding to a container, you implicitly instruct it how to create and manage the value you want to acquire later.

---

0. Let's prepare some sample code in advance that we will use later.

```typescript
class Store {
  foo(): string {
    return 'bar';  
  }
}
```

1. First grab the instance of the container, custom instance, or the global one. For the sake of clarity in this guide, we will use the global one, but the same patterns apply also to custom container instances.

```typescript
import {container} from 'erange';
```

2. Call the `.bind(...)` method on the container and provide an appropriate [Token](https://github.com/arklanq/erange/wiki/Glossary). We will use the class\* for this now, but the specification allows also the token to be a string, number or symbol.

```typescript
import {container} from 'erange';

container.bind(Store)
```

> By using the `.bind(...)` directive you are using the so-called "Binding DSL", another buzzy word 😀.

3. Next call one of the `.to___(...)` methods by chaining it right after the starting `.bind(...)` directive. Under the hood, we apply a [Provider](https://github.com/arklanq/erange/wiki/Glossary) corresponding to a specified earlier [Token](https://github.com/arklanq/erange/wiki/Glossary).

We can choose one of the following methods:

* `.toClass(...)` - Applies a [Class provider](https://github.com/arklanq/erange/wiki/Glossary) that initializes a given class during the resolution process.
* `.toInstance(...)` - Applies an [Instance provider](https://github.com/arklanq/erange/wiki/Glossary) that will cache the provided value and return it upon resolution unchanged.
* `.toFactory(...)` - Applies a [Factory provider](https://github.com/arklanq/erange/wiki/Glossary) that will call the specified factory function to produce the desired value.
* `.toAlias(...)` - Applies an [Alias provider](https://github.com/arklanq/erange/wiki/Glossary) that will instruct the resolution algorithm to search for value under different token.

```
import {container} from 'erange';

container.bind(Store).toClass(Store);
```

In our example, we are instructing the container to bind the [Class provider](https://github.com/arklanq/erange/wiki/Glossary) to the [Token](https://github.com/arklanq/erange/wiki/Glossary) which is an equivalent of the class name.

---

* Actually class name is used as a key to the container's map, not the class itself.