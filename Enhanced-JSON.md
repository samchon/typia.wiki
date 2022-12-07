## JSON Schema
```typescript
export function application<
    Types extends unknown[],
    Purpose extends "ajv" | "swagger",
    Prefix extends string = Purpose extends "ajv"
        ? "components#/schemas"
        : "#/components/schemas",
>(): IJsonApplication;
```

You can easily compose JSON schema through `application()` function.

To generate a JSON schema through the `application()` function, you should specialize at leat two generic arguments, `Types` and `Purpose`. Target types must be capsuled in a tuple (array) type. Also, select one of `ajv` or `swagger` following your `Purpose`. About `IJsonApplication` type, read below definitions:

  - [IJsonApplication.ts](https://github.com/samchon/typescript-json/blob/master/src/schemas/IJsonApplication.ts)
  - [IJsonComponents.ts](https://github.com/samchon/typescript-json/blob/master/src/schemas/IJsonComponents.ts)
  - [IJsonSchema.ts](https://github.com/samchon/typescript-json/blob/master/src/schemas/IJsonSchema.ts)

Also, you can utilize comment tags for filling special properties of JSON schema like `title` or `format`. Furthermore, defining special types like `int` that is not supported in TypeScript through comment tags are also possible. About those comment tags, read [comment tags](#comment-tags) section.

By the way, the reason why you're using this `application()` is for generating a swagger documents, I recommend you to use my another library [nestia](Nestia). It will automate the swagger documents generation, by analyzing your entire backend server code.

> For reference, different between `ajv` and `swagger` of JSON schema is on whether supporting tuple and pattern property types or not. `ajv` supports them, but `swagger` does not. Therefore, when you've defined a tuple type or template literal key type, they would be converted to union array type and just a string key type in `swagger` mode JSON schema.



## `parse()` functions
```typescript
export function isParse<T>(input: string): T | null;
export function assertParse<T>(input: string): T;
export function validateParse<T>(input: string): IValidation<T>;

export function createIsParse<T>(): (input: string) => T | null;
export function createAssertParse<T>(): (input: string) => T;
export function createValidateParse<T>(): (input: string) => IValidation<T>;
```

You can safely convert JSON string to JavaScript instance with type validation.

Unlike native `JSON.stringify()` function who returns any type instance, `isParse()` validates instance type after parsing and returns `null` value if the parsed value is not following the target type `T`. Of course, if the parsed value matched with type `T`, it would be directly returned.

However, if you want to know the reason why the parsed value is not matched with the target type `T`, you can use `assertParse()` or `validateParse()` functions instead. Those functions also can replace the `isParse()` function when the target type `T` is *nullable* 

Also, if you want to create a reusable parser function of same type, you can use factory functions instead. Choose one of below functions suitable for your purpose. Anyway, whether use the factory functions or not, never forget to specializing the generic type `T`. If you omit to specifying the generic type, compile error would be occured.

  - Safe parsers
    - `isParse()`: returns `null` if not matched with the type `T`.
    - `assertParse()`: throws a `TypeGuardError` when not matched.
    - `validateParse()`
      - when matched, returns `IValidation.ISuccess<T>` with `value` property.
      - when not matched, returns `IValidation.IFailure` with `errors` property.
  - Factory functions
    - `createIsParse()`
    - `createAssertParse()`
    - `createValidateParse()`

```typescript
export class TypeGuardError extends Error {
    public readonly method: string;
    public readonly path: string | undefined;
    public readonly expected: string;
    public readonly value: any;
}
```




## `stringify()` functions
![JSON conversion speed on each CPU](https://github.com/samchon/typescript-json/raw/master/benchmark/results/11th%20Gen%20Intel(R)%20Core(TM)%20i5-1135G7%20%40%202.40GHz/images/stringify.svg)

> Measured on [Intel i5-1135g7, Surface Pro 8](https://github.com/samchon/typescript-json/tree/master/benchmark/results/11th%20Gen%20Intel(R)%20Core(TM)%20i5-1135G7%20%40%202.40GHz#stringify)

```typescript
export function stringify<T>(input: T): string;
export function isStringify<T>(input: T): string | null;
export function assertStringify<T>(input: T): string;
export function validateStringify<T>(input: T): IValidation<string>;

export function createStringify<T>(): (input: T) => string;
export function createIsStringify<T>(): (input: T) => string | null;
export function createAssertStringify<T>(): (input: T) => string;
export function createValidateStringify<T>(): (input: T) => IValidation<string>;
```

When you call `TSON.stringify()` function instead of the native `JSON.stringify()`, the JSON conversion time would be 8x times faster. Also, you can perform such super-fast JSON string conversion vey easily, with only one line: `TSON.stringify<T>(input)`.

However, the `stringify()` function does not validate whether `input` value is following the type `T` or not. Therefore, if `input` value is not following the type `T`, unexpected behavior or error could be happened (occured). If you want to avoid such unfortunate siutation, you can utilize below functions instead. 

Below functions validate `input` value before JSON string conversion.

  - `isStringify()`: returns `null` if `input` value is not following the type `T`.
  - `assertStringify()`: throws a `TypeGuardError` when mismatched.
  - `validateStringify()`
    - when matched, returns `IValidation.ISuccess<string>` with `value` property.
    - otherse mismatched, returns `IValidation.IFailure` with `errors` property.

Also, if you want to create a reusable encoder function of same type, you can use factory functions intead. Choose one of below functions suitable for your purpose. Note that, never forget to specializing target type `T`. If you omit to specifying the generic type, compile error would be occured.

  - `createStringify()`
  - `createIsStringify()`
  - `createAssertStringify()`
  - `createValidateStringify()`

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
You can utilize comments and comment tags to constructing special fields of JSON schema. 

If you write any comment on a property, it would fill `IJsonSchema.description` field. When you write a comment tag starting with `@` symbol, it would be converted to proper special fields of JSON schema considering its type. Also, all of such comment tags would be stored in the `x-tson-jsDocTags` for 3rd party libraries.

Let's read [IJsonSchema.ts](https://github.com/samchon/typescript-json/blob/master/src/schemas/IJsonSchema.ts) code again and try to guess where each comment tags would be stored in. I think it may not such hard. Of course, if you want to utilize comment tags for validation process in [parse](#parse-functions) and [stringify](#stringify-functions) functions, you can use both JSON schema and [Runtime Validator - Comment Tags](Runtime-Validators#comment-tags), at the same time.

  - Supported comment tags
    - common
      - `@deprecated`
      - `@title {string}`
    - number
      - `@type {"int"|"uint"}`
      - `@minimum {number}`
      - `@maximum {number}`
      - `@exclusiveMinimum {number}`
      - `@exclusiveMaximum {number}`
      - `@multipleOf {number}`
    - string
      - `@minLength {number}`
      - `@maxLength {number}`
      - `@pattern {regex}`
      - `@format {keyword}` - [list of keywords](https://opis.io/json-schema/2.x/formats.html)
    - array
      - `@minItems {number}`
      - `@maxItems {number}`

```typescript
import { IJsDocTagInfo } from "../metadata/IJsDocTagInfo";
import { IMetadataTag } from "../metadata/IMetadataTag";

import { Atomic } from "../typings/Atomic";

export type IJsonSchema = IJsonSchema.NotUnknown | IJsonSchema.IUnknown;
export namespace IJsonSchema {
    export type NotUnknown =
        | IEnumeration<"boolean">
        | IEnumeration<"number">
        | IEnumeration<"bigint">
        | IEnumeration<"string">
        | IBoolean
        | INumber
        | IBigInt
        | IString
        | IArray
        | ITuple
        | IOneOf
        | IReference
        | IRecursiveReference
        | INullOnly;

    /* -----------------------------------------------------------
        ATOMICS
    ----------------------------------------------------------- */
    export interface IEnumeration<Literal extends Atomic.Literal>
        extends IAtomic<Literal> {
        enum: Array<Atomic.Mapper[Literal]>;
    }
    export interface IAtomic<Literal extends Atomic.Literal>
        extends ISignificant<Literal> {
        default?: Atomic.Mapper[Literal];
    }
    export interface IString extends IAtomic<"string"> {
        minLength?: number;
        maxLength?: number;
        pattern?: string;
        format?: string;
    }
    export interface INumber extends IAtomic<"number" | "integer"> {
        minimum?: number;
        maximum?: number;
        exclusiveMinimum?: number;
        exclusiveMaximum?: number;
        multipleOf?: number;
    }
    export interface IBoolean extends IAtomic<"boolean"> {}
    export interface IBigInt extends IAtomic<"bigint"> {}

    /* -----------------------------------------------------------
        OBJECTS
    ----------------------------------------------------------- */
    export interface IArray extends ISignificant<"array"> {
        items: IJsonSchema;
        minItems?: number;
        maxItems?: number;
    }
    export interface ITuple extends ISignificant<"array"> {
        items: IJsonSchema[];
    }
    export interface IReference extends IAttribute {
        $ref: string;
    }
    export interface IRecursiveReference extends IAttribute {
        $recursiveRef: string;
    }
    export interface INullOnly extends IAttribute {
        type: "null";
    }

    /* -----------------------------------------------------------
        MISCELLANEOUS
    ----------------------------------------------------------- */
    export interface IOneOf extends IAttribute {
        oneOf: IJsonSchema[];
    }
    export interface IUnknown {}

    export interface ISignificant<Literal extends string> extends IAttribute {
        type: Literal;
        nullable: boolean;
    }
    export interface IAttribute {
        deprecated?: boolean;
        title?: string;
        description?: string;
        "x-tson-metaTags"?: IMetadataTag[];
        "x-tson-jsDocTags"?: IJsDocTagInfo[];
        "x-tson-required"?: boolean;
    }
}
```