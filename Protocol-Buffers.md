> Not implemented yet

## `message()` function
```typescript
export function message<T>(): string;
```

`typescript-json` supports a `message()` function returning `string` value which represents protocol buffer message structure like below. With this `message()` function, you can generate `*.proto` files for other languages. Of course, debugging for [encode()](#encode-function) and [decode()](#decode-function) functions is also possible.

```typescript
import TSON from "typescript-json";

interface Member {
    /**
     * @type uint32
     */
    id: number;
    name: string;
    email: string;
}
const message: string = TSON.message<Member>();
```

> ```bash
> message Member {
>   uint32 id = 1;
>   string name = 2;
>   string email = 3;
> }
> ```



## `decode()` function
```typescript
export function decode<T>(buffer: Buffer): T;
export function createDecode<T>(): (buffer: Buffer) => T;
```



## `encode()` functions
```typescript
// ENCODERS FUNCTIONS
export function encode<T>(input: T): Buffer;
export function isEncode<T>(input: T): Buffer | null;
export function assertEncode<T>(input: T): Buffer;

// FACTORY FUNCTIONS
export function createEncode<T>(): (input: T) => Buffer;
export function createIsEncode<T>(): (input: T) => Buffer | null;
export function createAssertEncode<T>(): (input: T) => Buffer;
```

When you call `encode()` function of `typescript-json`, you can convert an JavaScript instance to binary data of protocol buffer spec following type `T`. 

Also, if you want to validate instance type before the binary data conversion, you can use `isEncode()` or `assertEncode()` function instead. The `isEncode()` function would return `null` value when parameter `input` is not following the type `T`. The `assertEncode()` function would throw `TypeGuardError` exception when parameter `input` is not following the type `T`.






## Comment Tags