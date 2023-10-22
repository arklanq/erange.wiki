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

ℹ️ That's all for now. I advise you to also look at [Useful tips & tricks](https://github.com/arklanq/erange/wiki/Useful-tips-&-tricks) page to get better knowledge of some useful tricks you can use in Erange.