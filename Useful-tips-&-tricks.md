The following tips and tricks are presented here to make your life easier while working with Erange.

<br/>

* In some cases, you want to create a binding and instantly resolve the value that comes from the binding. The ["bind & resolve"](https://github.com/arklanq/erange/wiki/Bind-&-resolve) feature was created for such purposes.

```typescript
const store: Store = container.bind(Store).resolve();
```

<br/>

* Harness the power of Custom scopes

Jump to [Custom scope | In‐depth explanation](https://github.com/arklanq/erange/wiki/Custom-scope-%7C-In%E2%80%90depth-explanation)
section and see how powerful it can be!

<br/>

* Use default providers and/or scopes. Don't write unnecessary code if it's not needed.

```typescript
// Full binding syntax
container.bind(PaymentProvider).toClass(PayPalPaymentProvider).in(Scope.SINGLETON);

// Provider here is optional and defaults to Class provider so we omit the `.toClass(...)` directive.
// Learn more about default providers: https://github.com/arklanq/erange/wiki/Binding-token
container.bind(Store).in(Scope.TRANSIENT);

// Scope here is optional and defaults to Singleton scope so we omit the `.in(...)` directive.
// Learn more about default scopes: https://github.com/arklanq/erange/wiki/Applying-provider
container.bind('SERVER_PORT').toInstance(3000);

// Concise syntax: provider defaults to Class provider and scope defaults to Singleton scope.
// On resolve we will get an instance of the ErrorBoundary class.
container.bind(ErrorBoundary);

// Concise syntax: provider defaults to Instance provider and scope defaults to Singleton scope.
// On resolve we will get simply the same string as the token is: 'SAMPLE_TEXT'.
container.bind('SAMPLE_TEXT');
```

<br />
<p align="right">
  <a href="https://github.com/arklanq/erange/wiki/Modular-container">
    <img src="https://img.shields.io/badge/next-1769aa?style=for-the-badge" height="32">
  </a>
</p>
