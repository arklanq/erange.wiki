The following tips and tricks are presented here to make your life easier while working with Erange.

* In some cases, you want to create a binding and instantly resolve the value that comes from the binding. The ["bind & resolve"](https://github.com/arklanq/erange/wiki/Bind-&-resolve) feature was created for such purposes.

```typescript
const store: Store = container.bind(Store).resolve();
```

<br/>

* Use default providers and/or scopes. Don't write unnecessary code if it's not needed.

```typescript
// Full binding syntax
const pp: PaymentProvider = container.bind(PaymentProvider).toClass(PayPalPaymentProvider).inScope(Scope.SINGLETON).resolve();

// Provider here is optional and defaults to Class provider so we omit the `.toClass(...)` directive.
// Learn more about default providers: https://github.com/arklanq/erange/wiki/Binding-token
const store: Store = container.bind(Store).in(Scope.SINGLETON).resolve();

// Scope here is optional and defaults to Singleton scope so we omit the `.inScope(...)` directive.
// Learn more about default scopes: https://github.com/arklanq/erange/wiki/Applying-provider
const port: string = container.bind('SERVER_PORT').toInstance(3000).resolve();

// Concise syntax: provider defaults to Class provider and scope defaults to Transient scope.
container.bind(ErrorBoundary);
```

