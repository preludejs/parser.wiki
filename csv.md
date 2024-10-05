[Home](../wiki/Home) / csv

# csv

## Functions

### comma()

```ts
function comma(reader): t<",">
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`","`\>

#### Defined in

[rfc4180/comma.ts:3](https://github.com/preludejs/parser/blob/master/src/rfc4180/comma.ts#L3)

***

### cr()

```ts
function cr(reader): t<"\r">
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<"\r"\>

#### Defined in

[rfc4180/cr.ts:3](https://github.com/preludejs/parser/blob/master/src/rfc4180/cr.ts#L3)

***

### dquote()

```ts
function dquote(reader): t<"\"">
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<"\""\>

#### Defined in

[rfc4180/dquote.ts:3](https://github.com/preludejs/parser/blob/master/src/rfc4180/dquote.ts#L3)

***

### dquote2()

```ts
function dquote2(reader): t<"\"\"">
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<"\"\""\>

#### Defined in

[rfc4180/dquote2.ts:3](https://github.com/preludejs/parser/blob/master/src/rfc4180/dquote2.ts#L3)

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

[rfc4180/escaped.ts:4](https://github.com/preludejs/parser/blob/master/src/rfc4180/escaped.ts#L4)

***

### field()

```ts
function field(reader): t<string>
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`string`\>

#### Defined in

[rfc4180/field.ts:5](https://github.com/preludejs/parser/blob/master/src/rfc4180/field.ts#L5)

***

### file()

```ts
function file(reader): t<string[][]>
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`string`[][]\>

#### Defined in

[rfc4180/file.ts:5](https://github.com/preludejs/parser/blob/master/src/rfc4180/file.ts#L5)

***

### lf()

```ts
function lf(reader): t<"\n">
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<"\n"\>

#### Defined in

[rfc4180/lf.ts:3](https://github.com/preludejs/parser/blob/master/src/rfc4180/lf.ts#L3)

***

### nl()

```ts
function nl(reader): t<"\n" | "\r\n">
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<"\n" \| "\r\n"\>

#### Defined in

[rfc4180/nl.ts:3](https://github.com/preludejs/parser/blob/master/src/rfc4180/nl.ts#L3)

***

### nonEscaped()

```ts
function nonEscaped(reader): t<string>
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`string`\>

#### Defined in

[rfc4180/non-excaped.ts:5](https://github.com/preludejs/parser/blob/master/src/rfc4180/non-excaped.ts#L5)

***

### parse()

```ts
function parse(input): string[][]
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `input` | `string` |

#### Returns

`string`[][]

#### Defined in

[rfc4180/parse.ts:5](https://github.com/preludejs/parser/blob/master/src/rfc4180/parse.ts#L5)

***

### record()

```ts
function record(reader): t<string[]>
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`string`[]\>

#### Defined in

[rfc4180/record.ts:5](https://github.com/preludejs/parser/blob/master/src/rfc4180/record.ts#L5)

***

### textdata()

```ts
function textdata(reader): t<string>
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`string`\>

#### Defined in

[rfc4180/textdata.ts:3](https://github.com/preludejs/parser/blob/master/src/rfc4180/textdata.ts#L3)
