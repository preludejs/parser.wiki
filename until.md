[Home](../wiki/Home) / until

# until

## References

### default

Renames and re-exports [until](../wiki/until#until)

## Functions

### until()

```ts
function until<T>(parser): t<{
  head: string;
  tail: Parsed<T>;
}>
```

#### Type Parameters

| Type Parameter |
| ------ |
| `T` *extends* [`Liftable`](../wiki/parser#liftablet)\<`unknown`\> |

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `parser` | `T` |

#### Returns

[`t`](../wiki/parser#tt)\<\{
  `head`: `string`;
  `tail`: [`Parsed`](../wiki/parser#parsedt)\<`T`\>;
 \}\>

parser that consumes reader until tail-parser succeeds.

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `head` | `string` | [until.ts:8](https://github.com/preludejs/parser/blob/master/src/until.ts#L8) |
| `tail` | [`Parsed`](../wiki/parser#parsedt)\<`T`\> | [until.ts:8](https://github.com/preludejs/parser/blob/master/src/until.ts#L8) |

#### Defined in

[until.ts:8](https://github.com/preludejs/parser/blob/master/src/until.ts#L8)
