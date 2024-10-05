[Home](../wiki/Home) / pair

# pair

## References

### default

Renames and re-exports [pair](../wiki/pair#pair)

## Functions

### pair()

```ts
function pair<A, B>(a, b): t<[Parsed<A>, Parsed<B>]>
```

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

[`t`](../wiki/parser#tt)\<[[`Parsed`](../wiki/parser#parsedt)\<`A`\>, [`Parsed`](../wiki/parser#parsedt)\<`B`\>]\>

#### Defined in

[pair.ts:5](https://github.com/preludejs/parser/blob/master/src/pair.ts#L5)
