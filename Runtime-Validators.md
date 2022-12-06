## Powerful Validator
```typescript
export function is<T>(input: unknown | T): input is T; // true of false
export function assert<T>(input: unknown | T): T; // throws `TypeGuardError`
export function validate<T>(input: unknown | T): IValidation<T>;
```

With `typescript-json`, you can validate instance type very easily, with only one line. Unlike other validation libraries requiring extra dedications like JSON schema definition or surplus decorator function call, `typescript-json` needs only pure TypeScript type.

Also, such only one line validation is extremely faster than other validator libraries. Comparing with `class-validator` who is the most famous in TypeScript backend developers with `NestJS`, `typescript-json` is maximum 15,000x times faster than `class-validator`.

Furthermore, advantages of `typescript-json` do not stop at ease of use and superfast validation speed, but also extend to stability. As `typescript-json` supports every TypeScript type spec, it can validate complicate union type that other validator libraries never can handle like below.

![Is Function Benchmark](https://github.com/samchon/typescript-json/raw/master/benchmark/results/11th%20Gen%20Intel(R)%20Core(TM)%20i5-1135G7%20%40%202.40GHz/images/is.svg)

> Measured on [Intel i5-1135g7, Surface Pro 8](https://github.com/samchon/typescript-json/tree/master/benchmark/results/11th%20Gen%20Intel(R)%20Core(TM)%20i5-1135G7%20%40%202.40GHz#is)

Components               | `TSON` | `TypeBox` | `ajv` | `io-ts` | `zod` | `C.V.`
-------------------------|--------|-----------|-------|---------|-------|------------------
**Easy to use**          | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ 
[Object (simple)](https://github.com/samchon/typescript-json/blob/master/test/structures/ObjectSimple.ts)          | ✔ | ✔ | ✔ | ✔ | ✔ | ✔
[Object (hierarchical)](https://github.com/samchon/typescript-json/blob/master/test/structures/ObjectHierarchical.ts)    | ✔ | ✔ | ✔ | ✔ | ✔ | ✔
[Object (recursive)](https://github.com/samchon/typescript-json/blob/master/test/structures/ObjectRecursive.ts)       | ✔ | ❌ | ✔ | ✔ | ✔ | ✔ | ✔
[Object (union, implicit)](https://github.com/samchon/typescript-json/blob/master/test/structures/ObjectUnionImplicit.ts) | ✅ | ❌ | ❌ | ❌ | ❌ | ❌
[Object (union, explicit)](https://github.com/samchon/typescript-json/blob/master/test/structures/ObjectUnionExplicit.ts) | ✔ | ✔ | ✔ | ✔ | ✔ | ❌
[Object (additional tags)](https://github.com/samchon/typescript-json/#comment-tags)        | ✔ | ✔ | ✔ | ✔ | ✔ | ✔
[Object (template literal types)](https://github.com/samchon/typescript-json/blob/master/test/structures/TemplateUnion.ts) | ✔ | ✔ | ✔ | ❌ | ❌ | ❌
[Object (dynamic properties)](https://github.com/samchon/typescript-json/blob/master/test/structures/DynamicTemplate.ts) | ✔ | ✔ | ✔ | ❌ | ❌ | ❌
[Array (hierarchical)](https://github.com/samchon/typescript-json/blob/master/test/structures/ArrayHierarchical.ts)     | ✔ | ✔ | ✔ | ✔ | ✔ | ✔
[Array (recursive)](https://github.com/samchon/typescript-json/blob/master/test/structures/ArrayRecursive.ts)        | ✔ | ✔ | ✔ | ✔ | ✔ | ❌
[Array (recursive, union)](https://github.com/samchon/typescript-json/blob/master/test/structures/ArrayRecursiveUnionExplicit.ts) | ✔ | ✔ | ❌ | ✔ | ✔ | ❌
[Array (R+U, implicit)](https://github.com/samchon/typescript-json/blob/master/test/structures/ArrayRecursiveUnionImplicit.ts)    | ✅ | ❌ | ❌ | ❌ | ❌ | ❌
[**Ultimate Union Type**](https://github.com/samchon/typescript-json/blob/master/src/schemas/IJsonSchema.ts)  | ✅ | ❌ | ❌ | ❌ | ❌ | ❌




## `is()` function
```typescript
export function is<T>(input: unknown): input is T;
export function is<T>(input: T): boolean;
```

`typescript-json` supports a simple `is()` function returning `boolean` value. The returned `boolean` value means whether parameter `input` is following the type `T` or not. Also, when the `input` value is matched with the type `T`, it would be automatically casted to the type `T`, too. 

You can utilize this `is()` function with only one line, just like below:

```typescript
import TSON from "typescript-json";

interface IMember {
    id: number;
    name: string;
    email: string;
}

const exact: boolean = TSON.is<IMember>({
    id: "samchon", // wrong
    name: null, // wrong
    email: "samchon.github@gmail.com" // wrong
});
console.log(exact);
```

> ```bash
> false
> ```

However, as this `is()` function returns only `boolean` value, you can't know what's wrong with the `input` parameter, when it's not following the type `T`. To know the detailed reason why, you can use [assert()](#assert-function) and [validate()](#validate-function) functions instead.

Also, if you want much strict validator function that even does not allow any superfluous property not listed on the type `T`, you can use [strict validators](#strict-validators) like `equals()` function instead.




## `assert()` function
```typescript
export function assert<T>(input: unknown): T;
export function assert<T>(input: T): T;

export class TypeGuardError extends Error {
    public readonly method: string;
    public readonly path: string | undefined;
    public readonly expected: string;
    public readonly value: any;
}
```

`assert()` function throws `TypeGuardError` exception when parameter `input` instance is not following the type `T`. The `TypeGuardError` exception would store the first type error information had met in the validation process.

```typescript
import TSON from "typescript-json";

interface IMember {
    id: number;
    name: string;
    email: string;
}

try {
    TSON.assert<IMember>({
        id: "samchon", // wrong
        name: null, // wrong
        email: "samchon.github@gmail.com"
    });
} catch (exp) {
    if (exp instanceof TSON.TypeGuardError)
        console.log(exp.path, exp.expected, exp.value);
}
```

> ```bash
> $input.id number null
> ```

However, as this `assert()` function detects only the first type error of the `input` parameter, you can't know all the detailed reasons why the `input` parameter is not following the type `T`. To know all the detailed reasons, you can use [validate()](#validate-function) function instead.

By the way, you can find that some other validator libraries (`typebox` and `ajv`) are following speed of `typescript-json` in the [`is()` function](#is-function) benchmark. However, from this `assert()` function, any other validator library can't follow this `typescript-json`'s speed.

![Super-fast runtime validator](https://github.com/samchon/typescript-json/raw/master/benchmark/results/AMD%20Ryzen%207%205800H%20with%20Radeon%20Graphics/images/assert_po_iterate_pc.svg)

> Measured on [AMD R7 5800H, Asus g513](https://github.com/samchon/typescript-json/tree/master/benchmark/results/AMD%20Ryzen%207%205800H%20with%20Radeon%20Graphics#assert-iterate)

## `validate()` function
```typescript
export function validate<T>(input: unkonwn): IValidate<T>;
export function validate<T>(input: T): IValidate<T>;

export type IValidate<T> = IValidate.ISuccess<T> | IValidate.IFailure;
export namespace IValidate {
    export interface ISuccess<T> {
        success: true;
        errors: [];
        data: T;
    }
    export interface IFailure<T> {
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

```typescript
import TSON from "typescript-json";

interface IMember {
    id: number;
    name: string;
    email: string;
}

const result: TSON.IValidation<IMember> = TSON.validate<IMember>({
    id: "samchon", // wrong
    name: null, // wrong
    email: "samchon.github@gmail.com"
});
console.log(result);
```

> ```bash
> [
>   {
>     path: "$input.id",
>     expected: "number",
>     value: "samchon"
>   },
>   {
>     path: "$input.name",
>     expected: "string",
>     value: null
>   }
> ] 
> ```

## Strict Validators
```typescript
export function equals<T>(input: unknown): input is T;
export function assertEquals<T>(input: unkonwn): T;
export function validateEquals<T>(input: unknown): IValidate<T>;
```

```typescript
interface IPerson {
    id: number;
    name: string;
    email: string;
}

const person = {
    id: 1,
    name: "Jeongho Nam",
    email: "samchon.github@gmail.com",
    superfluous: null, // superfluous property
};

TSON.is<IPerson>(person); // true, allow superfluous property
TSON.equals<IPerson>(person); // false, do not allow
```

## Factory Functions
```typescript
export function createIs<T>(): (input: unknown) => input is T;
export function createAssert<T>(): (input: unknown) => T;
export function createValidate<T>(): (input: unknown) => IValidate<T>;

export function createEquals<T>(): (input: unknown) => input is T;
export function createAssertEquals<T>(): (input: unknown) => T;
export function createValidateEquals<T>(): (input: unknown) => IValidate<T>;
```



## Comment Tags
You can enhance your type for validation by writing comment tags.

Below table shows list of supported comment tags. You can utilize those tags by writing in comments like below example structure `TagExample`. Look at them and utilize those comment tags to make your TypeScript program to be safer and more convenient.

Also, don't worry about taking a mistake on using those comment tags. In that case, compile error would be occurred. By the compile level error detection, `typescript-json` is much stronger than any other runtime validator libraries using decorator functions, which can't catch any mistake on the compilation level.

Tag Kind | Target Type
------------|-----------------
`@type {"int"\|"uint"}` | number
`@range (number, number]` | number
`@minimum {number}` | number
`@maximum {number}` | number
`@exclusiveMinimum {number}` | number
`@exclusiveMaximum {number}` | number
`@multipleOf {number}` | number
`@step {number}` | number
`@length {number} \| [number, number)` | string
`@minLength {number}` | string
`@maxLength {number}` | string
`@format {"email"\|"uuid"\|"url"\|"ipv4"\|"ipv6"}` | string
`@pattern {string}` | string
`@items {number} \| [number, number)` | array
`@minItems {number}` | array
`@maxItems {number}` | array

```typescript
export interface TagExample {
    /* -----------------------------------------------------------
        ARRAYS
    ----------------------------------------------------------- */
    /**
     * You can limit array length like below.
     * 
     * @minItems 3
     * @maxItems 10
     * 
     * Also, you can use `@items` tag instead.
     * 
     * @items (5, 10] --> 5 < length <= 10
     * @items [7      --> 7 <= length
     * @items 12)     --> length < 12
     * 
     * Furthermore, you can use additional tags for each item.
     * 
     * @type uint
     * @format uuid
     */
    array: Array<string|number>;

    /**
     * If two-dimensional array comes, length limit would work for 
     * both 1st and 2nd level arrays. Also using additional tags 
     * for each item (string) would still work.
     * 
     * @items (5, 10)
     * @format url
     */
    matrix: string[][];

    /* -----------------------------------------------------------
        NUMBERS
    ----------------------------------------------------------- */
    /**
     * Type of number.
     * 
     * It must be one of integer or unsigned integer.
     * 
     * @type int
     * @type uint
     */
    type: number;

    /**
     * You can limit range of numeric value like below.
     * 
     * @minimum 5
     * @maximum 10
     * 
     * Also, you can use `@range` tag instead.
     * 
     * @range (5, 10] --> 5 < x <= 10
     * @range [7      --> 7 <= x
     * @range 12)     --> x < 12
     */
    range: number;

    /**
     * Step tag requires minimum or exclusiveMinimum tag.
     * 
     * 3, 13, 23, 33, ...
     * 
     * @step 10
     * @exclusiveMinimum 3
     * @range [3
     */
    step: number;

    /**
     * Value must be multiple of the given number.
     * 
     * -5, 0, 5, 10, 15, ...
     * 
     * @multipleOf 5
     */
    multipleOf: number;

    /* -----------------------------------------------------------
        STRINGS
    ----------------------------------------------------------- */
    /**
     * You can limit string length like below.
     * 
     * @minLength 3
     * @maxLength 10
     * 
     * Also, you can use `@length` tag instead.
     * 
     * @length 10      --> length = 10
     * @length [3, 7]  --> 3 <= length && length <= 7
     * @length (5, 10) --> 5 < length && length < 10
     * @length [4      --> 4 < length
     * @length 7)      --> length < 7
     */
    length: string;

    /**
     * Mobile number composed by only numbers.
     * 
     * Note that, `typescript-json` does not support flag of regex,
     * because JSON schema definition does not support it either.
     * Therefore, write regex pattern without `/` characters and flag.
     * 
     * @pattern ^0[0-9]{7,16} 
     *     -> RegExp(/[0-9]{7,16}/).test("01012345678")
     */
    mobile: string;

    /**
     * E-mail address.
     * 
     * @format email
     */
    email: string;

    /**
     * UUID value.
     * 
     * @format uuid
     */
    uuid: string;

    /**
     * URL address.
     * 
     * @format url
     */
    url: string;

    /**
     * IPv4 address.
     * 
     * @format ipv4
     */
    ipv4: string;

    /**
     * IPv6 address.
     * 
     * @format ipv6
     */
    ipv6: string;
}
```