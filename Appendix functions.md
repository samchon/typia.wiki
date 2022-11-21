## `clone()` functions
```typescript
export function clone<T>(input: T): T;
export function isClone<T>(input: T): T | null;
export function assertClone<T>(input: T): T;

export function createClone<T>(): (input: T) => T;
export function createIsClone<T>(): (input: T) => T | null;
export function createAssertClone<T>(): (input: T) => T;
```

You can safely deep copy instances like above.

If you sure the target type exactly, then utilize `clone()` function for fastest cloning. However, you want to realize safe deep clone, you can choose one of two functions instead; `isClone()` or `assertClone()`. When you need the deep copy function repeatedly, you can choose factory functions; `createClone()`, `createIsClone()`, `createAssertClone()`.




## `createObject` function
```typescript
export function createObject<T>(input: T): T;
```

2x faster (constant) object creator.

You know what? `JSON.parse()` is fater than literal object construction, if the object would be constructed only one time.

  - [Faster apps with JSON.parse (Chrome Dev Summit 2019)](https://www.youtube.com/watch?v=ff4fgQxPaO0)
  - [The cost of parsing JSON](https://v8.dev/blog/cost-of-javascript-2019#json)

`TSON.createObject()` is a transformer function which converts a literal object construction to a `JSON.parse()` function call expression with JSON string argument. Therefore, if you construct a literal object via this `TSON.createObject()` function, you can get benefit from both type safe and performance tuning at the same time.