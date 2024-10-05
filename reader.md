[Home](../wiki/Home) / reader

# reader

## Type Aliases

### Reader

```ts
type Reader: {
  input: string;
  offset: number;
};
```

#### Type declaration

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `input` | `string` | [reader.ts:2](https://github.com/preludejs/parser/blob/master/src/reader.ts#L2) |
| `offset` | `number` | [reader.ts:3](https://github.com/preludejs/parser/blob/master/src/reader.ts#L3) |

#### Defined in

[reader.ts:1](https://github.com/preludejs/parser/blob/master/src/reader.ts#L1)

***

### t

```ts
type t: Reader;
```

#### Defined in

[reader.ts:6](https://github.com/preludejs/parser/blob/master/src/reader.ts#L6)

## Functions

### advanced()

```ts
function advanced(reader, advance): Reader
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |
| `advance` | `number` |

#### Returns

[`Reader`](../wiki/reader#reader)

#### Defined in

[reader.ts:22](https://github.com/preludejs/parser/blob/master/src/reader.ts#L22)

***

### end()

```ts
function end(reader): boolean
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

`boolean`

`true` if end of input has been reached, `false` otherwise.

#### Defined in

[reader.ts:58](https://github.com/preludejs/parser/blob/master/src/reader.ts#L58)

***

### length()

```ts
function length(reader): number
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

`number`

length of remaining input.

#### Defined in

[reader.ts:49](https://github.com/preludejs/parser/blob/master/src/reader.ts#L49)

***

### mutable()

```ts
function mutable(reader): {
  input: string;
  offset: number;
}
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

```ts
{
  input: string;
  offset: number;
}
```

cloned reader as mutable object.

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `input` | `string` | [reader.ts:18](https://github.com/preludejs/parser/blob/master/src/reader.ts#L18) |
| `offset` | `number` | [reader.ts:18](https://github.com/preludejs/parser/blob/master/src/reader.ts#L18) |

#### Defined in

[reader.ts:18](https://github.com/preludejs/parser/blob/master/src/reader.ts#L18)

***

### of()

```ts
function of(input, offset): Reader
```

#### Parameters

| Parameter | Type | Default value |
| ------ | ------ | ------ |
| `input` | `string` | `undefined` |
| `offset` | `number` | `0` |

#### Returns

[`Reader`](../wiki/reader#reader)

reader from input string and optional offset (defaults to 0).

#### Defined in

[reader.ts:11](https://github.com/preludejs/parser/blob/master/src/reader.ts#L11)

***

### offsetOf()

```ts
function offsetOf(
   reader, 
   value, 
   position): number
```

#### Parameters

| Parameter | Type | Default value |
| ------ | ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) | `undefined` |
| `value` | `string` | `undefined` |
| `position` | `number` | `0` |

#### Returns

`number`

-1 if not found, otherwise offset of value.

#### Defined in

[reader.ts:39](https://github.com/preludejs/parser/blob/master/src/reader.ts#L39)

***

### peek()

```ts
function peek(reader, offset): undefined | string
```

#### Parameters

| Parameter | Type | Default value |
| ------ | ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) | `undefined` |
| `offset` | `number` | `0` |

#### Returns

`undefined` \| `string`

character at `offset` from current input position, `undefined` if out of bound.

#### Defined in

[reader.ts:29](https://github.com/preludejs/parser/blob/master/src/reader.ts#L29)

***

### rest()

```ts
function rest(reader): string
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

`string`

rest of input.

#### Defined in

[reader.ts:44](https://github.com/preludejs/parser/blob/master/src/reader.ts#L44)

***

### slice()

```ts
function slice(
   reader, 
   start, 
   end): string
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |
| `start` | `number` |
| `end` | `number` |

#### Returns

`string`

#### Defined in

[reader.ts:53](https://github.com/preludejs/parser/blob/master/src/reader.ts#L53)

***

### startsWith()

```ts
function startsWith(
   reader, 
   prefix, 
   position): boolean
```

#### Parameters

| Parameter | Type | Default value |
| ------ | ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) | `undefined` |
| `prefix` | `string` | `undefined` |
| `position` | `number` | `0` |

#### Returns

`boolean`

`true` if input starts with provided `prefix`, `false` otherwise.

#### Defined in

[reader.ts:34](https://github.com/preludejs/parser/blob/master/src/reader.ts#L34)
