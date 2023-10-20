### Hey, you! Yes, you, read this first!

The words in the title are just buzzwords, read about them briefly and you'll see for yourself that they're not as scary as they make them out to be. Don't worry if you don't understand everything right away. As you progress further, read more, and see examples, it will be easier for you to grasp the topic.

### What Is Inversion of Control?

**Inversion of Control** is a principle in software engineering which transfers the control of objects or portions of a program to a container or framework. We most often use it in the context of object-oriented programming.

In contrast with traditional programming, in which our custom code makes calls to a library, IoC enables a framework to take control of the flow of a program and make calls to our custom code. To enable this, frameworks use abstractions with additional behavior built in.

The advantages of this architecture are:
* decoupling the execution of a task from its implementation;
* making it easier to switch between different implementations;
* greater modularity of a program;
* greater ease in testing a program by isolating a component or mocking its dependencies, and allowing components to communicate through contracts.

We can achieve **Inversion of Control** through various mechanisms such as: Strategy design pattern, Service Locator pattern, Factory pattern, and **Dependency Injection (DI)**.

### What Is Dependency Injection?

**Dependency injection** is a pattern we can use to implement IoC, where the control being inverted is setting an object’s dependencies.

Connecting objects with other objects, or “injecting” objects into other objects, is done by an assembler rather than by the objects themselves.

Here’s how we would create an object dependency in traditional programming:

```typescript
class Store {
    private item: Item;
 
    constructor() {
        this.item = new ItemImplementation();
    }
}
```

By using DI, we can rewrite the example without specifying the implementation of the Item that we want:

```typescript
public class Store {
    private item: Item;

    constructor(container: Container) {
        this.item = container.resolve(Item);
    }
}
```

### End notes

Both IoC and DI are simple concepts, but they have deep implications in the way we structure our systems, so they’re well worth understanding fully.

---

#### Learn more

* [Dependency injection / Wikipedia](https://en.wikipedia.org/wiki/Dependency_injection)
* [Inversion of control (IoC) / Wikipedia](https://en.wikipedia.org/wiki/Inversion_of_control)
* [Intro to Inversion of Control and Dependency Injection with Spring](https://www.baeldung.com/inversion-control-and-dependency-injection-in-spring)
* [Dependency injection in JavaScript / snyk.io](https://snyk.io/blog/dependency-injection-in-javascript/)
* [Dependency Injection - Design Patterns in JavaScript / TomDoesTech](https://www.youtube.com/watch?v=W-Szy00-g_8&ab_channel=TomDoesTech)

<br />
<p align="right">
  <a href="https://github.com/arklanq/erange/wiki/About-Erange">
    <img src="https://img.shields.io/badge/next-1769aa?style=for-the-badge" height="32">
  </a>
</p>