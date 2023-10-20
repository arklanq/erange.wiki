**Erange** (pronounced 'arrange') - flexible, lightweight, and easy-to-use dependency injection for JS/TS.

[Dependency injection](https://en.wikipedia.org/wiki/Dependency_injection) is an [inversion of control (IoC)](https://en.wikipedia.org/wiki/Inversion_of_control) technique wherein you delegate instantiation of dependencies to the IoC container, instead of doing it in your own code imperatively.

There are many advantages to using dependency injection, but doing so manually often leads to a large amount of boilerplate code to be written. `Erange` is a framework that makes it possible to write code that uses dependency injection without the hassle of writing much of that boilerplate code.

---

Using `Erange` you will instruct the container with the bindings between tokens and values and expect it to resolve those values dynamically, on demand.

Put simply, `Erange` alleviates the need for factories and the use of the `new` keyword in your JS/TS code. You will still need to write factories in some cases, but your code will not depend directly on them. Your code will be easier to change, unit test, and reuse in other contexts.

---

See also:

* [Dependency injection in JavaScript / snyk.io](https://snyk.io/blog/dependency-injection-in-javascript/)
* [Dependency Injection - Design Patterns in JavaScript / TomDoesTech](https://www.youtube.com/watch?v=W-Szy00-g_8&ab_channel=TomDoesTech)