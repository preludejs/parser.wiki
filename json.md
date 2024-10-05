[Home](../wiki/Home) / json

# json

## Functions

### array()

```ts
function array<T>(parser): t<T[]>
```

#### Type Parameters

| Type Parameter |
| ------ |
| `T` |

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `parser` | [`t`](../wiki/parser#tt)\<`T`\> |

#### Returns

[`t`](../wiki/parser#tt)\<`T`[]\>

#### Defined in

[rfc8259/array.ts:15](https://github.com/preludejs/parser/blob/master/src/rfc8259/array.ts#L15)

***

### beginArray()

```ts
function beginArray(reader): t<"[">
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`"["`\>

#### Defined in

[rfc8259/array.ts:8](https://github.com/preludejs/parser/blob/master/src/rfc8259/array.ts#L8)

***

### beginObject()

```ts
function beginObject(reader): t<"{">
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`"{"`\>

#### Defined in

[rfc8259/object.ts:9](https://github.com/preludejs/parser/blob/master/src/rfc8259/object.ts#L9)

***

### char()

```ts
function char(reader): t<string>
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`string`\>

#### Defined in

[rfc8259/string.ts:27](https://github.com/preludejs/parser/blob/master/src/rfc8259/string.ts#L27)

***

### decimalPoint()

```ts
function decimalPoint(reader): t<".">
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`"."`\>

#### Defined in

[rfc8259/number.ts:11](https://github.com/preludejs/parser/blob/master/src/rfc8259/number.ts#L11)

***

### digit()

```ts
function digit(reader): t<string>
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`string`\>

#### Defined in

[rfc8259/number.ts:14](https://github.com/preludejs/parser/blob/master/src/rfc8259/number.ts#L14)

***

### digit19()

```ts
function digit19(reader): t<string>
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`string`\>

#### Defined in

[rfc8259/number.ts:17](https://github.com/preludejs/parser/blob/master/src/rfc8259/number.ts#L17)

***

### e()

```ts
function e(reader): t<string>
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`string`\>

#### Defined in

[rfc8259/number.ts:20](https://github.com/preludejs/parser/blob/master/src/rfc8259/number.ts#L20)

***

### endArray()

```ts
function endArray(reader): t<"]">
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`"]"`\>

#### Defined in

[rfc8259/array.ts:11](https://github.com/preludejs/parser/blob/master/src/rfc8259/array.ts#L11)

***

### endObject()

```ts
function endObject(reader): t<"}">
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`"}"`\>

#### Defined in

[rfc8259/object.ts:12](https://github.com/preludejs/parser/blob/master/src/rfc8259/object.ts#L12)

***

### escape()

```ts
function escape(reader): t<"\">
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<"\\"\>

#### Defined in

[rfc8259/string.ts:15](https://github.com/preludejs/parser/blob/master/src/rfc8259/string.ts#L15)

***

### escaped()

```ts
function escaped(reader): t<string>
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`string`\>

#### Defined in

[rfc8259/string.ts:18](https://github.com/preludejs/parser/blob/master/src/rfc8259/string.ts#L18)

***

### exp()

```ts
function exp(reader): t<string>
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`string`\>

#### Defined in

[rfc8259/number.ts:35](https://github.com/preludejs/parser/blob/master/src/rfc8259/number.ts#L35)

***

### false()

```ts
function false(reader): t<false>
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`false`\>

#### Defined in

[rfc8259/false.ts:3](https://github.com/preludejs/parser/blob/master/src/rfc8259/false.ts#L3)

***

### frac()

```ts
function frac(reader): t<string>
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`string`\>

#### Defined in

[rfc8259/number.ts:38](https://github.com/preludejs/parser/blob/master/src/rfc8259/number.ts#L38)

***

### hexdigit()

```ts
function hexdigit(reader): t<string>
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`string`\>

#### Defined in

[rfc8259/string.ts:12](https://github.com/preludejs/parser/blob/master/src/rfc8259/string.ts#L12)

***

### int()

```ts
function int(reader): t<string>
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`string`\>

#### Defined in

[rfc8259/number.ts:23](https://github.com/preludejs/parser/blob/master/src/rfc8259/number.ts#L23)

***

### json()

```ts
function json(reader): t<unknown>
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`unknown`\>

#### Defined in

[rfc8259/json.ts:25](https://github.com/preludejs/parser/blob/master/src/rfc8259/json.ts#L25)

***

### member()

```ts
function member<T>(value): t<[string, undefined | T]>
```

#### Type Parameters

| Type Parameter |
| ------ |
| `T` |

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `value` | [`t`](../wiki/parser#tt)\<`T`\> |

#### Returns

[`t`](../wiki/parser#tt)\<[`string`, `undefined` \| `T`]\>

#### Defined in

[rfc8259/object.ts:19](https://github.com/preludejs/parser/blob/master/src/rfc8259/object.ts#L19)

***

### minus()

```ts
function minus(reader): t<"-">
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`"-"`\>

#### Defined in

[rfc8259/number.ts:29](https://github.com/preludejs/parser/blob/master/src/rfc8259/number.ts#L29)

***

### nameSeparator()

```ts
function nameSeparator(reader): t<":">
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`":"`\>

#### Defined in

[rfc8259/object.ts:15](https://github.com/preludejs/parser/blob/master/src/rfc8259/object.ts#L15)

***

### null()

```ts
function null(reader): t<null>
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`null`\>

#### Defined in

[rfc8259/null.ts:3](https://github.com/preludejs/parser/blob/master/src/rfc8259/null.ts#L3)

***

### number()

```ts
function number(reader): t<number>
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`number`\>

#### Defined in

[rfc8259/number.ts:41](https://github.com/preludejs/parser/blob/master/src/rfc8259/number.ts#L41)

***

### object()

```ts
function object<T>(value): t<Record<string, undefined | T>>
```

#### Type Parameters

| Type Parameter |
| ------ |
| `T` |

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `value` | [`t`](../wiki/parser#tt)\<`T`\> |

#### Returns

[`t`](../wiki/parser#tt)\<`Record`\<`string`, `undefined` \| `T`\>\>

#### Defined in

[rfc8259/object.ts:23](https://github.com/preludejs/parser/blob/master/src/rfc8259/object.ts#L23)

***

### parse()

```ts
function parse(input): unknown
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `input` | `string` |

#### Returns

`unknown`

#### Defined in

[rfc8259/parse.ts:4](https://github.com/preludejs/parser/blob/master/src/rfc8259/parse.ts#L4)

***

### plus()

```ts
function plus(reader): t<"+">
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`"+"`\>

#### Defined in

[rfc8259/number.ts:32](https://github.com/preludejs/parser/blob/master/src/rfc8259/number.ts#L32)

***

### quotationMark()

```ts
function quotationMark(reader): t<"\"">
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<"\""\>

#### Defined in

[rfc8259/string.ts:30](https://github.com/preludejs/parser/blob/master/src/rfc8259/string.ts#L30)

***

### string()

```ts
function string(reader): t<string>
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`string`\>

#### Defined in

[rfc8259/string.ts:33](https://github.com/preludejs/parser/blob/master/src/rfc8259/string.ts#L33)

***

### true()

```ts
function true(reader): t<true>
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`true`\>

#### Defined in

[rfc8259/true.ts:3](https://github.com/preludejs/parser/blob/master/src/rfc8259/true.ts#L3)

***

### unescaped()

```ts
function unescaped(reader): t<string>
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`string`\>

#### Defined in

[rfc8259/string.ts:24](https://github.com/preludejs/parser/blob/master/src/rfc8259/string.ts#L24)

***

### value()

```ts
function value(reader): t<unknown>
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`unknown`\>

#### Defined in

[rfc8259/json.ts:13](https://github.com/preludejs/parser/blob/master/src/rfc8259/json.ts#L13)

***

### valueSeparator()

```ts
function valueSeparator(reader): t<",">
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`","`\>

#### Defined in

[rfc8259/value-separator.ts:3](https://github.com/preludejs/parser/blob/master/src/rfc8259/value-separator.ts#L3)
