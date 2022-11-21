```typescript
export function stringify<T>(input: T): string;
export function isStringify<T>(input: T): string | null;
export function assertStringify<T>(input: T): string;

export function createStringify<T>(): (input: T) => string;
export function createIsStringify<T>(): (input: T) => string | null;
export function createAssertStringify<T>(): (input: T) => string;
```

## 10x faster function
## Safe stringify functions
## Factory functions