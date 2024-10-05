[Home](../wiki/Home) / sexp

# sexp

## References

### default

Renames and re-exports [parser](../wiki/sexp#parser)

## Type Aliases

### Sexp

```ts
type Sexp: string | Sexp[];
```

#### Defined in

[sexp.ts:15](https://github.com/preludejs/parser/blob/master/src/sexp.ts#L15)

***

### t

```ts
type t: Sexp;
```

#### Defined in

[sexp.ts:18](https://github.com/preludejs/parser/blob/master/src/sexp.ts#L18)

## Functions

### lparen()

```ts
function lparen(reader): t<"(">
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`"("`\>

#### Defined in

[sexp.ts:21](https://github.com/preludejs/parser/blob/master/src/sexp.ts#L21)

***

### parser()

```ts
function parser(input): Sexp
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `input` | `string` |

#### Returns

[`Sexp`](../wiki/sexp#sexp)

#### Defined in

[sexp.ts:37](https://github.com/preludejs/parser/blob/master/src/sexp.ts#L37)

***

### rparen()

```ts
function rparen(reader): t<")">
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`")"`\>

#### Defined in

[sexp.ts:24](https://github.com/preludejs/parser/blob/master/src/sexp.ts#L24)

***

### sexp()

```ts
function sexp(reader): t<Sexp>
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<[`Sexp`](../wiki/sexp#sexp)\>

#### Defined in

[sexp.ts:33](https://github.com/preludejs/parser/blob/master/src/sexp.ts#L33)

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

[sexp.ts:30](https://github.com/preludejs/parser/blob/master/src/sexp.ts#L30)

***

### unquoted()

```ts
function unquoted(reader): t<string>
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

#### Returns

[`t`](../wiki/result#tt)\<`string`\>

#### Defined in

[sexp.ts:27](https://github.com/preludejs/parser/blob/master/src/sexp.ts#L27)
