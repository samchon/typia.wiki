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

## `parse()` functions
```typescript
export function isParse<T>(input: string): T | null;
export function assertParse<T>(input: string): T;
export function validateParse<T>(input: string): IValidation<T>;

export function createIsParse<T>(): (input: string) => T | null;
export function createAssertParse<T>(): (input: string) => T;
export function createValidateParse<T>(): (input: string) => IValidation<T>;
```


## `stringify()` functions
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


## Comment Tags