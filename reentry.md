[Home](../wiki/Home) / reentry

# reentry

## Functions

### enter()

```ts
function enter(reader, parser): boolean
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |
| `parser` | [`t`](../wiki/parser#tt)\<`unknown`\> |

#### Returns

`boolean`

#### Defined in

[reentry.ts:7](https://github.com/preludejs/parser/blob/master/src/reentry.ts#L7)

***

### guard()

```ts
function guard(
   reader, 
   parser, 
   f): void
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |
| `parser` | [`t`](../wiki/parser#tt)\<`unknown`\> |
| `f` | () => `void` |

#### Returns

`void`

#### Defined in

[reentry.ts:25](https://github.com/preludejs/parser/blob/master/src/reentry.ts#L25)

***

### leave()

```ts
function leave(reader, parser): boolean
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |
| `parser` | [`t`](../wiki/parser#tt)\<`unknown`\> |

#### Returns

`boolean`

#### Defined in

[reentry.ts:21](https://github.com/preludejs/parser/blob/master/src/reentry.ts#L21)
