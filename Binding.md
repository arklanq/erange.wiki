The Erange's container is responsible for creating, storing, as well as managing the life cycle of the values we store in it. However, before the container can do so, we need to instruct it how to do it. Here comes the binding logic.

When you add a new binding to a container, you implicitly instruct it how to create and manage the value you want to acquire later.

---

**0.** Let's prepare some sample code in advance that we will use later.

```typescript
class Store {
  foo(): string {
    return 'bar';  
  }
}
```

<br />

**1.** First grab the instance of the container, custom instance, or the global one. For the sake of clarity in this guide, we will use the global one, but the same patterns apply also to custom container instances.

```typescript
import {container} from 'erange';
```

<br />

**2.** Call the `.bind(...)` method on the container and provide an appropriate [Token](https://github.com/arklanq/erange/wiki/Glossary). We will use the class\* for this now, but the specification allows also the token to be a string, number or symbol.

```typescript
import {container} from 'erange';

container.bind(Store)
```

✅ If you abandon the binding process at this step the container will deduct some reasonable defaults:

* If the token is a string, number, or symbol, an [Instance provider](https://github.com/arklanq/erange/wiki/Glossary) will be created automatically, storing the same value as the token represents.
* If the token is a class, a [Class provider](https://github.com/arklanq/erange/wiki/Glossary) will be created.

> By using the `.bind(...)` directive you are using the so-called "Binding DSL", another buzzy word 😀.

<br />

**3.** Next apply the [Provider](https://github.com/arklanq/erange/wiki/Glossary). To do so just call one of the `.to_____(...)` methods by chaining it right after the starting `.bind(...)` directive.

We can choose one of the following methods:

* `.toClass(...)` - Applies a [Class provider](https://github.com/arklanq/erange/wiki/Glossary) that initializes a given class during the resolution process.
* `.toInstance(...)` - Applies an [Instance provider](https://github.com/arklanq/erange/wiki/Glossary) that will cache the provided value and return it upon resolution unchanged.
* `.toFactory(...)` - Applies a [Factory provider](https://github.com/arklanq/erange/wiki/Glossary) that will call the specified factory function to produce the desired value.
* `.toAlias(...)` - Applies an [Alias provider](https://github.com/arklanq/erange/wiki/Glossary) that will instruct the resolution algorithm to search for value under different token.

```typescript
import {container} from 'erange';

container.bind(Store).toClass(Store);
```

In our example, we are instructing the container to bind the [Class provider](https://github.com/arklanq/erange/wiki/Glossary) to the [Token](https://github.com/arklanq/erange/wiki/Glossary) which is an equivalent of the class name. Each time the resolution algorithm invokes the provider new class instance will be created.

We will also cover each type of provider in the following guides.

✅ If you abandon the binding process at this step the container will deduct some reasonable defaults:

* If the provider is a [Class provider](https://github.com/arklanq/erange/wiki/Glossary) or [Factory provider](https://github.com/arklanq/erange/wiki/Glossary), the [Transient scope](https://github.com/arklanq/erange/wiki/Glossary) will be chosen.
* If the provider is an [Instance provider](https://github.com/arklanq/erange/wiki/Glossary) or [Alias provider](https://github.com/arklanq/erange/wiki/Glossary), the [Singleton scope](https://github.com/arklanq/erange/wiki/Glossary) will be chosen. In fact, it doesn't make sense to choose different scope for this kind of providers.

<br />

**4.** Pick a scope. Call `.InScope(...)` method, providing the appropriate scope value.

* Transient scope - a new value will be created with each resolve (like a new class will be instantiated for each resolution);
* Singleton scope - each resolve will return the same value across the container (will be cached forever);
* Custom scope - coming soon**.

```typescript
import {container, Scope} from 'erange';

container.bind(Store).toClass(Store).inScope(Scope.SINGLETON);
```

### WORK IN PROGRESS

---

* Actually class name is used as a key to the container's map, not the class itself.