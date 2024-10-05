[Home](../wiki/Home) / maybe

# maybe

## References

### default

Renames and re-exports [maybe](../wiki/maybe#maybe)

## Functions

### maybe()

```ts
function maybe<A>(parser): Parser<undefined | Parsed<Lifted<A>>>
```

#### Type Parameters

| Type Parameter |
| ------ |
| `A` *extends* [`Liftable`](../wiki/parser#liftablet) |

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `parser` | `A` |

#### Returns

[`Parser`](../wiki/parser#parsert)\<`undefined` \| [`Parsed`](../wiki/parser#parsedt)\<[`Lifted`](../wiki/parser#liftedt)\<`A`\>\>\>

#### Defined in

[maybe.ts:5](https://github.com/preludejs/parser/blob/master/src/maybe.ts#L5)
