**Container** - The general principle behind the Inversion of Control is to give the container a token, and in exchange you get an instance/value. You can think simply of the container as being a map. Your application code declares the dependencies it needs, and container fetches them for you from its map. Each entry in the map consists of two parts: tokens and providers (see below ⬇️).

**Token** - a key in the map that is used to fetch a particular value from the map. Can be a `string`, `number`, `symbol` and even a `class`\*.

**Provider** - a value in the map that is used to create objects for your application. There are different types of providers, some of them we will list here:
* class provider - given a class, instantiates it and returns the resulting instance;
* instance provider - static value we will reuse in our code;
* 

**Binding** -

\* Actually class name is used as a key to the container's map, not the class itself.