### Introductory words

Since the concept of custom scopes is non-trivial, we will discuss it here in detail.

---

### Understand the topic
- The value will be produced once and cached.
- As long as you have access to the anchor, the value will be stored in the container's cache.
- Once you lose access to the anchor, ie. there are no more references to this anchor, the value will be purged.

---

### Example, step by step, explained
- In the example below we are building a simple Express.js app with one middleware and one route handler.

```javascript
import express from 'express';

const app = express();
const port = 3000;

// Middleware
app.use((request, response, next) => {
  next();
});

// Route handler
app.get('/', (request, response) => {
  response.send('Hello World!');
});

app.listen(port, () => {
  console.log(`App listening on port ${port}.`);
});
```

- In the middleware, we will create a `User` object and bind it in the container, applying custom scope and using the request object as an anchor.

```javascript
// Middleware
app.use((request, response, next) => {
  const userId = request.header('x-user-id');
  const user = userId ? {type: 'member', id: userId} : {type: 'guest'};
  
  container.bind('USER').toInstance(user).in(request);

  next();
});
```

- When the route handler is invoked, you have access to a `request` object, thanks to this you can resolve the value, passing (the same) request object as an anchor to the `.resolve(...)` directive.

```javascript
// Route handler
app.get('/', (request, response) => {
  const user = container.resolve('USER', request);

  response.send(`Hello ${user.type}!`);
});
```

- But when we are out of the request-response lifecycle, the request object (our anchor) is no longer accessible. Based on that we cannot resolve the value without the original anchor.

```javascript
// Route handler
app.get('/', (request, response) => {
  const user = container.resolve('USER', request);

  response.send(`Hello ${user.type}!`);

  worker();
});

function worker() {
  console.log('Heavy work...');
  container.resolve('USER', ???); // ¯\_(ツ)_/¯
}
```

- We would like to make some cleanup here to remove the bound value (user object) from the container as the request-response lifecycle has ended, there is no point in keeping these values any longer. Fortunately, you do not have to do this manually, erange will erase those bindings and their respective values from the container **automatically**.

```markdown
### But how?

If there are no more references to the anchor (request object in our case), the container will erase bindings and purge values associated with the no longer accessible anchor.

### How does it work?
See https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WeakMap
```

---

### What can be an anchor?

Any object (not null), function, and symbol are considered to be valid anchors for custom scope.