## `random()` function
```typescript
export function random<T>(g?: Partial<IRandomGenerator>): Primitive<T>;
export function createRandom<T>(g?: Partial<IRandomGenerator>): () => Primitive<T>;
```

With `random<T>()` function, you can easily generate every random data what you want.

Just specify argument `T`, then `typia` will do everything.




## Comment Tags
You can specialize the behavior of `random()` function by using comment tags.

Below table shows list of supported comment tags. 

You can utilize those tags like below example structure `TagExample`.

If you want to define custom tags, see [Customization](#customization) section.

Tag Name | Target Type
---------|-----------------
`@type {"int"\|"uint"}` | number
`@minimum {number}` | number
`@maximum {number}` | number
`@exclusiveMinimum {number}` | number
`@exclusiveMaximum {number}` | number
`@multipleOf {number}` | number
`@step {number}` | number
`@length {number}` | string
`@minLength {number}` | string
`@maxLength {number}` | string
`@format {"email"\|"uuid"\|"url"\|"ipv4"\|"ipv6"\|"date"\|"date-time"}` | string
`@pattern {string}` | string
`@items {number}` | array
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
     * Also, you can use `@items` tag to fix length.
     * 
     * @items 5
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
     * @minItems 5
     * @maxItems 10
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
     * Also, you can use exclusive tags instead
     * 
     * @exclusiveMinimum 4
     * @exclusiveMaximum 11
     */
    range: number;

    /**
     * Step tag requires minimum or exclusiveMinimum tag.
     * 
     * 3, 13, 23, 33, ...
     * 
     * @step 10
     * @exclusiveMinimum 3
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
     * Also, you can use `@length` tag to fix length.
     * 
     * @length 7
     */
    length: string;

    /**
     * Mobile number composed by only numbers.
     * 
     * Note that, `typia` does not support flag of regex,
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

    /**
     * YYYY-MM-DD
     *
     * @format date
     */
    date: string;

    /**
     * Every datetime format passing `!isNaN(new Date(str).getTime())`
     *
     * @format date-time
     */
    datetime: string;
}
```


## Customization
You can add custom [comment tags](#comment-tags) for random data generation like below.

If you want to see detailed type definition about the `IRandomGenerator`, click below link:

  - [IRandomGenerator.ts](https://github.com/samchon/typia/blob/master/src/IRandomGenerator.ts)

```typescript
import typia from "typia";

export interface TagCustom {
    /**
     * Regular feature supported by typia
     *
     * @format uuid
     */
    id: string;

    /**
     * Custom feature composed with "$" + number
     *
     * @dollar
     */
    dollar: string;

    /**
     * Custom feature composed with string + "abcd"
     *
     * @postfix abcd
     */
    postfix: string;

    /**
     * Custom feature meaning x^y
     *
     * @powerOf 10
     */
    log: number;
}

const data: TagCustom = typia.random<TagCustom>({
    customs: {
        string: (tags: typia.IRandomGenerator.ICommentTag[]) => {
            if (tags.find((t) => t.name === "dollar") !== undefined)
                return "$" + RandomGenerator.integer();

            const postfix = tags.find((t) => t.name === "postfix");
            if (postfix !== undefined)
                return RandomGenerator.string() + postfix.value;
        },
        number: (tags: typia.IRandomGenerator.ICommentTag[]) => {
            const powerOf = tags.find((t) => t.name === "powerOf");
            if (powerOf !== undefined)
                return Math.pow(
                    Number(powerOf.value),
                    RandomGenerator.integer(1, 4),
                );
        },
    }
});
```