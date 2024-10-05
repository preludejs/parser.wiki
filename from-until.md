[Home](../wiki/Home) / from-until

# from-until

## References

### default

Renames and re-exports [fromUntil](../wiki/from-until#fromuntil)

## Functions

### fromUntil()

```ts
function fromUntil<A, B>(a, b): t<{
  head: Parsed<A>;
  inner: string;
  tail: Parsed<B>;
}>
```

Parses input from `a` (head) until `b` (tail) returning inner string followed by head and tail.

#### Type Parameters

| Type Parameter |
| ------ |
| `A` *extends* [`Liftable`](../wiki/parser#liftablet)\<`unknown`\> |
| `B` *extends* [`Liftable`](../wiki/parser#liftablet)\<`unknown`\> |

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `a` | `A` |
| `b` | `B` |

#### Returns

[`t`](../wiki/parser#tt)\<\{
  `head`: [`Parsed`](../wiki/parser#parsedt)\<`A`\>;
  `inner`: `string`;
  `tail`: [`Parsed`](../wiki/parser#parsedt)\<`B`\>;
 \}\>

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `head` | [`Parsed`](../wiki/parser#parsedt)\<`A`\> | [from-until.ts:8](https://github.com/preludejs/parser/blob/master/src/from-until.ts#L8) |
| `inner` | `string` | [from-until.ts:8](https://github.com/preludejs/parser/blob/master/src/from-until.ts#L8) |
| `tail` | [`Parsed`](../wiki/parser#parsedt)\<`B`\> | [from-until.ts:8](https://github.com/preludejs/parser/blob/master/src/from-until.ts#L8) |

#### Defined in

[from-until.ts:8](https://github.com/preludejs/parser/blob/master/src/from-until.ts#L8)
