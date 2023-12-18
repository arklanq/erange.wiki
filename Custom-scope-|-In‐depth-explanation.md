> Since the concept of custom scopes is non-trivial, we will discuss it here.

#### Understand the topic
- The value will be produced once and cached.
- As long as you have access to the anchor, the value will be there - cached.
- Once you lose access to the anchor, ie. there are no more references to this anchor, the value will be purged.

#### Example, step by step, explained
- In the example below we are building a simple Express.js app with one middleware and one route handler.

```javascript
import express from 'express';

const app = express();
const port = 3000;

// Middleware
app.use((req, res, next) => {
  next();
});

// Route handler
app.get('/', (req, res) => {
  res.send('Hello World!');
});

app.listen(port, () => {
  console.log(`App listening on port ${port}.`);
});
```

- In the middleware, we will create a `User` object and bind it in the container, applying custom scope and using the request object as an anchor.

```javascript
// Middleware
app.use((req, res, next) => {
  const userId = req.header('x-user-id');
  const user = userId ? {type: 'member', id: userId} : {type: 'guest'};
  
  container.bind('USER').toInstance(user).in(req);

  next();
});
```

- When the route handler is invoked, you have access to a `request` object, thanks to this you can resolve the value, passing (the same) request object as an anchor to `.resolve(...)` directive.
- But when we are out of request-response scope, the value becomes inaccessible, as we cannot use the anchor (request object) to reference the value. Erange will make a smart move here and will automatically purge the value from the container.

```javascript
¯\_(ツ)_/¯
```