[Home](../wiki/Home) / parser

# parser

## Type Aliases

### IntersectionOfUnion\<T\>

```ts
type IntersectionOfUnion<T>: T extends unknown ? (_) => unknown : never extends (_) => unknown ? R : never;
```

#### Type Parameters

| Type Parameter |
| ------ |
| `T` |

#### Defined in

[parser.ts:34](https://github.com/preludejs/parser/blob/master/src/parser.ts#L34)

***

### Liftable\<T\>

```ts
type Liftable<T>: string | RegExp | Parser<T>;
```

#### Type Parameters

| Type Parameter | Default type |
| ------ | ------ |
| `T` | `unknown` |

#### Defined in

[parser.ts:20](https://github.com/preludejs/parser/blob/master/src/parser.ts#L20)

***

### Lifted\<T\>

```ts
type Lifted<T>: T extends string ? Parser<T> : T extends RegExp ? Parser<string> : T extends Parser ? T : never;
```

#### Type Parameters

| Type Parameter |
| ------ |
| `T` *extends* [`Liftable`](../wiki/parser#liftablet) |

#### Defined in

[parser.ts:25](https://github.com/preludejs/parser/blob/master/src/parser.ts#L25)

***

### Parsed\<T\>

```ts
type Parsed<T>: T extends Parser<infer R> ? R : T extends string ? T : T extends RegExp ? string : never;
```

#### Type Parameters

| Type Parameter |
| ------ |
| `T` |

#### Defined in

[parser.ts:11](https://github.com/preludejs/parser/blob/master/src/parser.ts#L11)

***

### Parser()\<T\>

```ts
type Parser<T>: (reader) => t<T>;
```

#### Type Parameters

| Type Parameter | Default type |
| ------ | ------ |
| `T` | `unknown` |

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`t`](../wiki/reader#t) |

#### Returns

[`t`](../wiki/result#tt)\<`T`\>

#### Defined in

[parser.ts:4](https://github.com/preludejs/parser/blob/master/src/parser.ts#L4)

***

### t\<T\>

```ts
type t<T>: Parser<T>;
```

#### Type Parameters

| Type Parameter | Default type |
| ------ | ------ |
| `T` | `unknown` |

#### Defined in

[parser.ts:8](https://github.com/preludejs/parser/blob/master/src/parser.ts#L8)

## Functions

### highlight()

```ts
function highlight(
   input, 
   offset, 
   context): string
```

#### Parameters

| Parameter | Type | Default value |
| ------ | ------ | ------ |
| `input` | `string` | `undefined` |
| `offset` | `number` | `undefined` |
| `context` | `number` | `20` |

#### Returns

`string`

#### Defined in

[parser.ts:55](https://github.com/preludejs/parser/blob/master/src/parser.ts#L55)

***

### lineColumn()

```ts
function lineColumn(input, offset): {
  column: number;
  line: number;
}
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `input` | `string` |
| `offset` | `number` |

#### Returns

```ts
{
  column: number;
  line: number;
}
```

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `column` | `number` | [parser.ts:51](https://github.com/preludejs/parser/blob/master/src/parser.ts#L51) |
| `line` | `number` | [parser.ts:51](https://github.com/preludejs/parser/blob/master/src/parser.ts#L51) |

#### Defined in

[parser.ts:40](https://github.com/preludejs/parser/blob/master/src/parser.ts#L40)

***

### parse()

```ts
function parse<A>(parser_, input): A
```

#### Type Parameters

| Type Parameter |
| ------ |
| `A` |

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `parser_` | [`Parser`](../wiki/parser#parsert)\<`A`\> |
| `input` | `string` |

#### Returns

`A`

#### Defined in

[parser.ts:75](https://github.com/preludejs/parser/blob/master/src/parser.ts#L75)

***

### parser()

```ts
function parser<A>(parser_): (input) => A
```

#### Type Parameters

| Type Parameter |
| ------ |
| `A` |

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `parser_` | [`Parser`](../wiki/parser#parsert)\<`A`\> |

#### Returns

`Function`

top level string to result parser asserting all input has been parsed.

##### Parameters

| Parameter | Type |
| ------ | ------ |
| `input` | `string` |

##### Returns

`A`

#### Throws

If parser fails or input is not fully exhausted.

#### Defined in

[parser.ts:91](https://github.com/preludejs/parser/blob/master/src/parser.ts#L91)
