[![GitHub license](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/samchon/typescript-json/blob/master/LICENSE)
[![npm version](https://img.shields.io/npm/v/typescript-json.svg)](https://www.npmjs.com/package/typescript-json)
[![Downloads](https://img.shields.io/npm/dm/typescript-json.svg)](https://www.npmjs.com/package/typescript-json)
[![Build Status](https://github.com/samchon/typescript-json/workflows/build/badge.svg)](https://github.com/samchon/typescript-json/actions?query=workflow%3Abuild)
[![Guide Documents](https://img.shields.io/badge/wiki-documentation-forestgreen)](https://github.com/samchon/typescript-json/wiki)

```typescript
//----
// RUNTIME VALIDATORS
//----
// ALLOW SUPERFLUOUS PROPERTIES
export function is<T>(input: unknown | T): input is T; // returns boolean
export function assert<T>(input: unknown | T): T; // throws TypeGuardError
export function validate<T>(input: unknown | T): IValidation<T>; // detailed

// DO NOT ALLOW SUPERFLUOUS PROPERTIES
export function equals<T>(input: unknown: T): input is T;
export function assertEquals<T>(input: unknown | T): T;
export function validateEquals<T>(input: unknown | T): IValidation<T>;

//----
// SERIALIZERS
//----
// JSON SCHEMA & STRINGIFY
export function application<[T, U, V]>(): IJsonApplication; // JSON schema
export function stringify<T>(input: T): string; // faster JSON.stringify()
export function isStringify<T>(input: T): string | null; // safe stringify
export function assertStringify<T>(input: T): string;

// PROTOCOL BUFFER
export function message<[T, U, V]>(): string; // Protocol Buffer message
export function decode<T>(buffer: Buffer): T; // decode protobuf to object
export function encode<T>(input: T): Buffer; // encode object to protobuf
export function isEncode<T>(input: T): Buffer | null; // safe encoder
export function assertEncode<T>(input: T): Buffer;
```

`typescript-json` is a transformer library of TypeScript, supporting below features:

  - Super-fast Runtime Validators
  - Protocol Buffer encoder and decoder
  - Safer and faster JSON stringify functions
  - JSON schema generator

All functions in `typescript-json` require **only one line**. You don't need any extra dedication like JSON schema definitions or decorator function calls. Just call `typescript-json` function with only one line like `TSON.assert<T>(input)`.

Also, as `typescript-json` performs AOT (Ahead of Time) compilation skill, its performance is much faster than other competitive libaries. For an example, when comparing validate function `is()` with other competitive libraries, `typescript-json` is maximum **15,000x times faster** than `class-validator`.

![Is Function Benchmark](https://github.com/samchon/typescript-json/raw/master/benchmark/results/11th%20Gen%20Intel(R)%20Core(TM)%20i5-1135G7%20%40%202.40GHz/images/is.svg)

> Measured on [Intel i5-1135g7, Surface Pro 8](https://github.com/samchon/typescript-json/tree/master/benchmark/results/11th%20Gen%20Intel(R)%20Core(TM)%20i5-1135G7%20%40%202.40GHz#is)