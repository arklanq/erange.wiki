**Container** - The general principle behind the Inversion of Control is to give the container a token, and in exchange you get an instance/value. You can think simply of the container as being a "map". Your application code declares the dependencies it needs, and the container fetches them for you from its map. Each entry in the map consists of two parts: **tokens** and **providers** which form **bindings**. The actual implementation of the container in Erange is far more complicated, but a map is a reasonable approximation of how it behaves so we will keep that as a simple "map" for the rest of the guide.

```typescript
import { Container } from 'erange';
```

<br />

**Modular container** - a `Container` extended with module support. Bindings can be marked as exported, and other modular containers can import them, enabling composition of independent bindings across multiple containers.

```typescript
import { ModularContainer } from 'erange';
```

<br />

**Module** - in the context of `ModularContainer`, simply a `ModularContainer` instance whose exported bindings are imported by another `ModularContainer`.

<br />

**Token** - a key that is used to fetch a particular value from the "map". Can be a `string`, `number`, `symbol`, or a `class`.

```typescript
import { type Token } from 'erange';
```

<br />

**Provider** - represents a factory in the "map" that is capable of creating and/or delivering values to your application.

There are a few different types of providers:
* **Class provider** - given a class, instantiates it and returns the resulting instance;
* **Instance provider** - holds a static value that will be cached and reused on resolution;
* **Factory provider** - calls a factory (a function or a class with a `create()` method) on demand and returns a resulting value;
* **Alias provider** - simply an alias to another token.

```typescript
// It's an internal type, you do not need to import it anywhere
```

<br />

**Function factory** - a plain function passed to `.toFactory(...)`. Receives the container as its only argument and returns the value.

```typescript
import { type FunctionFactory } from 'erange';
```

<br />

**Class factory** - a class with a `create()` method, passed to `.toFactory(...)`. Useful when the factory needs its own dependencies or internal state.

```typescript
import { type ClassFactory } from 'erange';
```

<br />

**Binding** - an object that corresponds to an entry in the "map". You add new entries to the container's "map" by creating bindings. Binding consists of two major pieces: token and provider. Besides this binding controls the behavior of the value resolution strategy based on the chosen scope.

```typescript
// It's an internal type, you do not need to import it anywhere
```

<br />

**Scope** - allows you to reuse values: for the lifetime of an application, a session, or a request.

There are (for now) three types of scopes available:
* **Transient scope** - a new value will be created with each resolve (like a new class will be instantiated for each resolution);
* **Singleton scope** - each resolve will return the same value across the container (will be cached forever);
* **Custom scope** - bound value will be tied to the lifespan of the anchor (cached as long as the anchor lives).

```typescript
import { Scope } from 'erange';
```

<br />

<p align="right">
  <a href="https://github.com/arklanq/erange/wiki/Binding">
    <img src="https://img.shields.io/badge/next-1769aa?style=for-the-badge" height="32">
  </a>
</p>
