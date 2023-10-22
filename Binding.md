## WORK IN PROGRESS, CAN BE A BIT CHAOS NOW

The Erange's container is responsible for creating, storing, as well as managing the life cycle of the values we store in it. However, before the container can do so, we need to instruct it how to do it. Here comes the binding logic.

When you add a new binding to a container, you implicitly instruct it how to create and manage the value you want to acquire later.

---

Let's start with some sample code that we will use later.

```typescript
class Store {
  foo(): string {
    return 'bar';  
  }
}
```

<br />

➡️ Now, you have to learn how you can acquire the `container` instance, which you can learn from the next page.

<br />
<p align="right">
  <a href="https://github.com/arklanq/erange/wiki/Obtaining-a-container">
    <img src="https://img.shields.io/badge/next-1769aa?style=for-the-badge" height="32">
  </a>
</p>

---

* Actually class name is used as a key to the container's map, not the class itself.