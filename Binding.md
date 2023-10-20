The Erange container is responsible for creating, storing, as well as managing the life cycle of the values we store in it. However, before the container can do this, we need to instruct it how to do it. Here comes the binding logic.

When you add a new binding to a container, you implicitly instruct it how to create and manage the value you want to acquire later.

---

1. First grab the instance of the container, custom instance, or the global one. For the sake of clarity in this guide, we will use the global one, but the same patterns apply also to custom container instances.

```typescript
import {container} from 'erange';
```

2. Call the `.bind(...)` method on the container and provide an appropriate [Token](https://github.com/arklanq/erange/wiki/Glossary). We will use simple string value for this now, but specification allows also the token to be a number, symbol, or even class\*.

```typescript
container.bind('SERVER_PORT')
```

By using the `.bind(...)` directive you are using the so-called "Binding DSL", another buzzy word 😀.

3. IN PROGRES =>>>

---

* Actually class name is used as a key to the container's map, not the class itself.