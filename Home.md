## Introduction
[![GitHub license](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/samchon/typescript-json/blob/master/LICENSE)
[![npm version](https://img.shields.io/npm/v/typescript-json.svg)](https://www.npmjs.com/package/typescript-json)
[![Downloads](https://img.shields.io/npm/dm/typescript-json.svg)](https://www.npmjs.com/package/typescript-json)
[![Build Status](https://github.com/samchon/typescript-json/workflows/build/badge.svg)](https://github.com/samchon/typescript-json/actions?query=workflow%3Abuild)
[![Guide Documents](https://img.shields.io/badge/wiki-documentation-forestgreen)](https://github.com/samchon/typescript-json/wiki)

```typescript
// RUNTIME VALIDATORS
export function is<T>(input: unknown | T): input is T; // returns boolean
export function assert<T>(input: unknown | T): T; // throws TypeGuardError
export function validate<T>(input: unknown | T): IValidation<T>; // detailed

// SCHEMA GENERATOR
export function message<[T, U, V]>(): string; // Protocol Buffer message
export function application<[T, U, V]>(): IJsonApplication; // JSON schema

// ENCODER & DECODER
export function stringify<T>(input: T): string; // faster JSON.stringify()
export function encode<T>(input: T): Buffer; // encode object to protobuf
export function decode<T>(buffer: Buffer): T; // decode protobuf to object
```

`ttype` is a transformer library of TypeScript Type, supporting below features:

  - Super-fast Runtime Validators
  - Protocol Buffer encoder and decoder
  - Safer and faster JSON stringify functions
  - JSON schema generator

All the functions in `ttype` require **only one line**. You don't need any extra dedication like JSON schema definition or decorator function call. Just call `ttype` function with only one line like `TSON.assert<T>(input)`.

Also, as `ttype` performs AOT (Ahead of Time) compilation skill through transformation, its performance is much powerful than other competitive libaries. For example, when comparing validation function `is()` with other libraries, `ttype` is maximum **15,000x times faster** than `class-validator`.

![Is Function Benchmark](https://github.com/samchon/typescript-json/raw/master/benchmark/results/11th%20Gen%20Intel(R)%20Core(TM)%20i5-1135G7%20%40%202.40GHz/images/is.svg)

> Measured on [Intel i5-1135g7, Surface Pro 8](https://github.com/samchon/typescript-json/tree/master/benchmark/results/11th%20Gen%20Intel(R)%20Core(TM)%20i5-1135G7%20%40%202.40GHz#is)




## Setup
### NPM Package
At first, install this `ttype` by the `npm install` command. 

Also, you need additional `devDependencies` to compile the TypeScript code with transformation. Therefore, install those all libraries `typescript`, `ttypescript` and `ts-node`. Inform that, `ttypescript` is not mis-writing. Do not forget to install the `ttypescript`.

```bash
npm install --save ttype

# ENSURE THOSE PACKAGES ARE INSTALLED
npm install --save-dev typescript
npm install --save-dev ttypescript
npm install --save-dev ts-node
```

### tsconfig.json
After the installation, you've to configure `tsconfig.json` file like below. 

Add a property `transform` and its value as `ttype/lib/transform` into `compilerOptions.plugins` array. When configuring, I recommend you to use the `strict` option, to enforce developers to distinguish whether each property is nullable or undefindable.

Also, you can configure additional properties like `numeric` and `functional`. The first, `numeric` is an option whether to test `Number.isNaN()` and `Number.isFinite()` to numeric value or not. The second, `functional` is an option whether to test function type or not. Default values of those options are all `true`.

```typescript
{
  "compilerOptions": {
    "strict": true,
    "plugins": [
      {
        "transform": "ttype/lib/transform",
        // "functional": true, // test function type
        // "numeric": true, // test `isNaN()` and `isFinite()`
      }
    ]
  }
}
```

After the `tsconfig.json` definition, you can compile `ttype` utilized code by using `ttypescript`. If you want to run your TypeScript file through `ts-node`, use `-C ttypescript` argument like below:

```bash
# COMPILE
npx ttsc

# WITH TS-NODE
npx ts-node -C ttypescript
```

### vite
Just open `vite.config.ts` file and assign `typescript: ttsc` property like below.

For reference, don't forget configuring [`tsconfig.json`](#tsconfigjson) file of above.

```typescript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import typescript from "@rollup/plugin-typescript";
import ttsc from "ttypescript";

// https://vitejs.dev/config/
export default defineConfig({
  plugins: [
    react(),
    typescript({
      typescript: ttsc,
    })
  ]
});
```

### webpack
If you're using `webpack` with `ts-loader`, configure the `webpack.config.js` file like below.

```javascript
const transform = require("ttype/lib/transform").default;

module.exports = {
    // I am hiding the rest of the webpack config
    module: {
        rules: [
            {
                test: /\.(ts|tsx)$/,
                exclude: /node_modules/,
                loader: 'ts-loader',
                options: {
                    getCustomTransformers: program => ({
                        before: [transform(program)]
                        // before: [
                        //     transform(program, {
                        //         functional: true,
                        //         numeric: true
                        // })
                        // ]
                    })
                }
            }
        ]
    }
};
```




## Features
[![Guide Documents](https://img.shields.io/badge/wiki-documentation-forestgreen)](https://github.com/samchon/typescript-json/wiki)

In here README documents, only summarized informations are provided. 

For more details, please refer to the [Guide Documents (wiki)](https://github.com/samchon/ttype/wiki).

> - **Runtime Validators**
>   - powerful validators
>   - `is()` function
>   - `assert()` function
>   - `validate()` function
>   - strict validators
>   - factory functions
>   - comment tags
> - **Protocol Buffer**
>   - `message()` function
>   - `encode()` function
>   - `decode()` functions
>   - comment tags
> - **JSON stringify functions**
>   - 10x faster function
>   - safe stringify functions
>   - factory functions
> - **JSON schema generator**
>   - `ajv` mode
>   - `swagger` mode
>   - comment tags
> - **Miscellaneous functions**
>   - `clone()` functions
>   - `createObject()` function

### Runtime Validators
```typescript
// ALLOW SUPERFLUOUS PROPERTIES
export function is<T>(input: T | unknown): input is T; // returns boolean
export function assert<T>(input: T | unknown): T; // throws `TypeGuardError`
export function validate<T>(input: T | unknown): IValidation<T>; // detailed

// DO NOT ALLOW SUPERFLUOUS PROPERTIES
export function equals<T>(input: T | unknown): boolean;
export function assertEquals<T>(input: T | unknown): T;
export function validateEquals<T>(input: T | unknown): IValidation;

// REUSABLE FACTORY FUNCTIONS
export function createIs<T>(): (input: unknown) => T;
export function createAssert<T>(): (input: unknown) => T;
export function createValidate<T>(): (input: unknown) => IValidation<T>;

export function createEquals<T>(): (input: unknown) => boolean;
export function createAssertEquals<T>(): (input: unknown) => T;
export function createValidateEquals<T>(): (input: unknown) => IValidation;
```

Type                     | Less Strict  | More Strict
-------------------------|--------------|--------------------
Returns boolean          | `is()`       | `equals()`
Throws `TypeGuardError`  | `assert()`   | `assertEquals()`
Detailed type error info | `validate()` | `validateEquals()`

`ttype` supports three type of validator functions: `is()`, `assert()` and `validate()`.

The 1st `is()` is a function returning boolean value whether parametric input is following the type `T` or not. The 2nd `assert()` function throws `TypeGuardError` when parameter input is not following the type `T` storing first type error had met. The 3rd `validate()` function archives all type errors into an `IValidation.errors` array.

If you want much strict validator functions that even do not allowing superfluous properties not written in the type `T`, you can use those functions intead; `equals()`, `assertEquals()` and `validateEquals()`. Otherwise you want to create reusable functions, you can utilize factory functions instead.

Furthermore, you can add special validation logics, like limiting range of numeric values, through **comment tags**. If you want to know more about this comment tags, please visit the Guide Documents ([Features > Runtime Validators > Comment Tags](Runtime-Validator#comment-tags)).

Anyway, comparing those validator functions with other competitive libaries, you can find that only `ttype` is able to validate complicate union type. It is because `ttype` is supporting entire TypeScript type specs. Therefore, adapt `ttype` with confidence. It can validate everything.

Moreover, validation speed of `ttype` is extremely faster than any other validation libraries. For an example, `ttype` is maximum 15,000x times faster than `class-validator`. Visit [benchmarks](Benchmarks#validate-functions) section of Guide Documents and feel how fast `ttype` is.

Components               | `TSON` | `TypeBox` | `ajv` | `io-ts` | `zod` | `C.V.`
-------------------------|--------|-----------|-------|---------|-------|------------------
**Easy to use**          | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ 
[Object (simple)](https://github.com/samchon/typescript-json/blob/master/test/structures/ObjectSimple.ts)          | ✔ | ✔ | ✔ | ✔ | ✔ | ✔
[Object (hierarchical)](https://github.com/samchon/typescript-json/blob/master/test/structures/ObjectHierarchical.ts)    | ✔ | ✔ | ✔ | ✔ | ✔ | ✔
[Object (recursive)](https://github.com/samchon/typescript-json/blob/master/test/structures/ObjectRecursive.ts)       | ✔ | ❌ | ✔ | ✔ | ✔ | ✔ | ✔
[Object (union, implicit)](https://github.com/samchon/typescript-json/blob/master/test/structures/ObjectUnionImplicit.ts) | ✅ | ❌ | ❌ | ❌ | ❌ | ❌
[Object (union, explicit)](https://github.com/samchon/typescript-json/blob/master/test/structures/ObjectUnionExplicit.ts) | ✔ | ✔ | ✔ | ✔ | ✔ | ❌
[Object (additional tags)](https://github.com/samchon/typescript-json/#comment-tags)        | ✔ | ✔ | ✔ | ✔ | ✔ | ✔
[Object (template literal types)](https://github.com/samchon/typescript-json/blob/master/test/structures/TemplateUnion.ts) | ✅ | ❌ | ❌ | ❌ | ❌ | ❌
[Object (dynamic properties)](https://github.com/samchon/typescript-json/blob/master/test/structures/DynamicTemplate.ts) | ✔ | ✔ | ✔ | ❌ | ❌ | ❌
[Array (hierarchical)](https://github.com/samchon/typescript-json/blob/master/test/structures/ArrayHierarchical.ts)     | ✔ | ✔ | ✔ | ✔ | ✔ | ✔
[Array (recursive)](https://github.com/samchon/typescript-json/blob/master/test/structures/ArrayRecursive.ts)        | ✔ | ✔ | ✔ | ✔ | ✔ | ❌
[Array (recursive, union)](https://github.com/samchon/typescript-json/blob/master/test/structures/ArrayRecursiveUnionExplicit.ts) | ✔ | ✔ | ❌ | ✔ | ✔ | ❌
[Array (R+U, implicit)](https://github.com/samchon/typescript-json/blob/master/test/structures/ArrayRecursiveUnionImplicit.ts)    | ✅ | ❌ | ❌ | ❌ | ❌ | ❌
[**Ultimate Union Type**](https://github.com/samchon/typescript-json/blob/master/src/schemas/IJsonSchema.ts)  | ✅ | ❌ | ❌ | ❌ | ❌ | ❌

> - TSON: `typescript-json`
> - C.V.: `class-validator`

### Protocol Buffer
```typescript
// PROTO MESSAGE & DECODE FUNCTION
export function message<T>(): string;
export function decode<T>(buffer: Buffer): T;

// ENCODE FUNCTIONS
export function encode<T>(input: T): Buffer;
export function isEncode<T>(input: T): Buffer | null;
export function assertEncode<T>(input: T): Buffer;
```

With `ttype`, you can use Protocol Buffer very easily.

### JSON stringify functions
```typescript
// FASTER STRINGIFY FUNCTIONS
export function stringify<T>(input: T): string; // not type safe, but fastest
export function isStringify<T>(input: T): string | null; // wrong type -> null
export function assertStringify<T>(input: T): string; // throws `TypeGuardError`

// REUSABLE FACTORY FUNCTIONS
export function createStringify<T>(): (input: T) => string;
export function createAssertStringify<T>(): (input: T) => string;
export function createIsStringify<T>(): (input: T) => string | null;
```

`ttype` supports (type safe) JSON stringify function and even faster than native.

![JSON string conversion speed](https://github.com/samchon/typescript-json/raw/master/benchmark/results/AMD%20Ryzen%207%205800H%20with%20Radeon%20Graphics/images/stringify.svg)

> Measured on [AMD R7 5800H](https://github.com/samchon/typescript-json/tree/master/benchmark/results/AMD%20Ryzen%207%205800H%20with%20Radeon%20Graphics#stringify)

### JSON Schema Generator
```typescript
export function application<
    Types extends unknown[],
    Purpose extends "swagger" | "ajv" = "swagger",
    Prefix extends string = Purpose extends "swagger"
        ? "#/components/schemas"
        : "components#/schemas",
>(): IJsonApplication;
```




## Appendix
### Nestia
https://github.com/samchon/nestia

NestJS supporter library of below features:

  - 15,000x times faster validation decorator (request body)
  - 10x faster and safer JSON stringify decorator (response body)
  - Automatic SDK generation
  - Automatic Swagger generation

```typescript
import core from "@nestia/core";
import { Controller } from"@nestjs/common";

@Controller()
export class BbsArticleCommentsController {
    // 10x faster and type safe JSON stringify decorator
    @core.TypedRoute.Post()
    public async store(
        // type safe url-path parameter
        @core.TypedParam("id", "uuid") id: string,

        // 15,000x faster validator
        @core.TypedBody() input: IBbsArticleComment.IStore
    ): Promise<IBbsArticleComment>;
}
```

### Reactia
https://github.com/samchon/reactia

Automatic frontend application or component generator by using `ttype` and `nestia`.

Only you need to do is using suitable theme for the automatic React component generation.

Input                      | Output
---------------------------|--------------
TypeScript Type            | React Component
NestJS backend source code | Frontend Application