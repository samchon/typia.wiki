> Not implemented yet

## `message()` function
```typescript
export function message<T>(): string;
```

`message()` function returns a Protocol Buffer message (structure) as a string value. 

With this `message()` function, you can share `*.proto` files with other languages. If you want to customize byte order or define specific type (that is not supported in the TypeScript) like `uint32`, use comment tags by following [comment tags](#comment-tags) section.

<!-- Also, you should know one thing: expression power of Protocol Buffer is extremely narrower than type system of TypeScript (same for other languages). Therefore, to convert Protocol Buffer to  -->

```typescript
import TSON from "typescript-json";

interface Member {
    /**
     * @type uint32
     */
    id: number;

    /**
     * @byteOrder 4
     */
    age: number;
    name: string;
    email: string;
}
const message: string = TSON.message<Member>();
```

> ```proto
> message Member {
>     uint32 id = 1;
>     string name = 2;
>     string email = 3;
>     double age = 4;
> }
> ```



## `decode()` function
```typescript
export function decode<T>(buffer: Uint8Array): T;
export function isDecode<T>(buffer: Uint8Array): T | null;
export function assertDecode<T>(buffer: Uint8Array): T;
export function validateDecode<T>(buffer: Uint8Array): IValidation<T>;

export function createDecode<T>(): (buffer: Uint8Array) => T;
export function createIsDecode<T>(): (buffer: Uint8Array) => T | null;
export function createAssertDecode<T>(): (buffer: Uint8Array) => T;
export function createValidateDecode<T>(): (buffer: Uint8Array) => IValidation<T>;
```

You can `decode()` binary data of Protocol Buffer to `T` typed JavaScript instance.

However, the `decode()` function does not validate whether converted JavaScript instance is perfectly matched with the type `T` or not. For example, if a property type is a constant literal type, `decode()` function does not validate whether the value is matched with the constant literal type or not, but validate only whether type of the property value is string or not.

To avoid such unfortunate situation, use below functions instead. Those functions would validate whether the converted JavaScript instance is perfectly matched with the type `T` or not. Also, if you want to create a reusable decoder function of same type, you can use factory functions instead. Choose one of below functions suitable for your purpose.

  - Perfect validation
    - `isDecode()`: returns `null` if not matched with the type `T`.
    - `assertDecode()`: throws a `TypeGuardError` when not matched.
    - `validateDecode()`
      - when matched, returns `IValidation.ISuccess<T>` with `value` property.
      - when not matched, returns `IValidation.IFailure` with `errors` property.
  - Factory functions
    - `createDecode()`
    - `createIsDecode()`
    - `createAssertDecode()`
    - `createValidateDecode()`

```typescript
export class TypeGuardError extends Error {
    public readonly method: string;
    public readonly path: string | undefined;
    public readonly expected: string;
    public readonly value: any;
}
```




## `encode()` functions
```typescript
// ENCODERS FUNCTIONS
export function encode<T>(input: T): Uint8Array;
export function isEncode<T>(input: T): Uint8Array | null;
export function assertEncode<T>(input: T): Uint8Array;
export function validateEncode<T>(input: T): IValidation<Uint8Array>;

// FACTORY FUNCTIONS
export function createEncode<T>(): (input: T) => Uint8Array;
export function createIsEncode<T>(): (input: T) => Uint8Array | null;
export function createAssertEncode<T>(): (input: T) => Uint8Array;
export function createValidateEncode<T>(): (input: T) => IValidation<Uint8Array>;
```

You can `encode()` an JavaScript instance to binary data of Protocol Buffer.

However, the `encode()` function does not validate whether `input` value is following the type `T` or not. Therefore, if `input` value is not following the type `T`, unexpected behavior or error could be happened (occured). If you want to avoid such unfortunate siutation, you can utilize below functions instead. 

Below functions validate `input` value before encoding to binary data of Protocol Buffer.

  - `isEncode()`: returns `null` if `input` value is not following the type `T`.
  - `assertEncode()`: throws a `TypeGuardError` when mismatched.
  - `validateEncode()`
    - when matched, returns `IValidation.ISuccess<Buffer>` with `value` property.
    - otherse mismatched, returns `IValidation.IFailure` with `errors` property.

Also, if you want to create a reusable encoder function of same type, you can use factory functions intead. Choose one of below functions suitable for your purpose. Note that, never forget to specializing target type `T`. If you omit to specifying the generic type, compile error would be occured.

  - `createEncode()`
  - `createIsEncode()`
  - `createAssertEncode()`
  - `createValidateEncode()`

```typescript
export type IValidation<T> = IValidation.ISuccess<T> | IValidation.IFailure;
export namespace IValidation {
    export interface ISuccess<T = unknown> {
        success: true;
        data: T;
        errors: [];
    }
    export interface IFailure {
        success: false;
        errors: IError[];
    }
    export interface IError {
        path: string;
        expected: string;
        value: any;
    }
}
```




## Comment Tags
By using comment tags, you can customize byte orders of Protocol Buffer message structure. 
Also, the comments tag make using special type that is not supported in the TypeScript possible, too. Read below example code, then you may understand how to utilize the commment tags. 

Let's read below example code, then you may understand how to use it. Of course, if you want to utilize comment tags for validation process in [decode](#decode-functions) and [encode](#encode-functions) functions, you can use both Protocol Buffer tags and [Runtime Validators - Comment Tags](Runtime-Validators#comment-tags), at the same time.

```typescript
export interface ICommentTags {
    /**
     * @type int32
     */
    int32: number;

    /**
     * @type int64
     */
    int64: number;

    /**
     * @type uint32
     */
    uint32: number;

    /**
     * @type uint64
     */
    uint64: number;

    /**
     * @type float
     */
    float: number;

    // NEED NOTHING
    double: number;

    /**
     * @byteOrder 1
     */
    byteOrder1: string;

    /**
     * @byteOrder 5
     */
    byteOrder5: booolean;
}
```

> ```protobuf
> message ICommentTags {
>     string byteOrder1 = 1; // custom order
>     int32 int32 = 2;
>     int64 int64 = 3;
>     uint32 uint32 = 4;
>     bool byteOrder5 = 5; // custom order
>     uint64 uint64 = 6;
>     float float = 7;
>     double double = 8;
> }
> ```




## Weaknesses
You know what? Expression power of Protocol Buffer is extremely narrower than type system of TypeScript. For example, Protocol Buffer can't express complicate union type containing array. Also, Protocol Buffer can't express multi dimensional array type, either.

In such reason, when converting TypeScript type to Protocol buffer message structure, lots of detour methods are being utilized. It would be nice if everyone designs with same detour expression, but usually each developer has their own designing style, so they all can use different bypass expressions for the same type. 

Note that, this is not only story of TypeScript, but also story of most programming languages like Java or C++. Developers are always getting suffered from such detour Protocol Buffer message designing. Therefore, if you're planning to share Protocol Buffer data with other languages or other system that is not using this `typescript-json`, you have to be careful of it - impossible to ensure design consistency.

Before using [decode()](#decode-function) or [encode()](#encode-functions) functions, you must check Protocol Buffer message structure through [message()](#message-function) function. During the inspection process, if required, you may consider downgrade design of type `T` to ensure consistency.

```typescript
// WHEN UNION TYPE OR MULTI DIMENSIONAL ARRAY COMES
export type Bucket = Directory | File[] | Array2D[];
export type Array2D = Array<Array<number>>;

TSON.message<Bucket>();
```

> ```protobuf
> // PROTOCOL BUFFER CAN'T EXPRESS THEM
> message __Main {
>     oneof value = {
>         Directory v1 = 1;
>         ArrayOfFile v2 = 2;
>         ArrayOfArray2D v3 = 3;
>     }
> }
> 
> // THEREFORE, DETOUR METHOD WOULD BE USED
> message ArrayOfFile {
>     repeated File value = 1;
> }
> message ArrayOfArray2D {
>     repeated Array2D value = 1;
> }
> message Array2D {
>     repeated Array1D value = 1;
> }
> message Array1D {
>     repeated double value = 1;
> }
> ```