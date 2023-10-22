In some cases, you want to create a binding and instantly resolve the value that comes from the binding.
The "Instant resolution" feature was created for such purposes.

Call a `.resolve()` method right after the end of the binding creation chain.

```typescript
// Call .resolve() at the end
const pp: PaymentProvider = container.bind(PaymentProvider).toClass(PayPalPaymentProvider).inScope(Scope.SINGLETON).resolve();

// Scope here is optional and defaults to Singleton scope.
const port: string = container.bind('SERVER_PORT').toInstance(3000).resolve();

// Provider here is optional and defaults to Class provider.
// Scope here is also optional and defaults to Transient scope.
const store: Store = container.bind(Store).resolve();
```

<br/>

➡️ You've taught the container how to create and manage values; now it's time to finally put them to use. Please proceed to the 'Resolution' section.

<br />
<p align="right">
  <a href="https://github.com/arklanq/erange/wiki/Resolution">
    <img src="https://img.shields.io/badge/next-1769aa?style=for-the-badge" height="32">
  </a>
</p>