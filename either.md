[Home](../wiki/Home) / either

# either

## References

### default

Renames and re-exports [either](../wiki/either#either)

## Functions

### either()

```ts
function either<A, B>(a, b): Parser<Parsed<A> | Parsed<B>>
```

#### Type Parameters

| Type Parameter |
| ------ |
| `A` *extends* [`Liftable`](../wiki/parser#liftablet) |
| `B` *extends* [`Liftable`](../wiki/parser#liftablet) |

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `a` | `A` |
| `b` | `B` |

#### Returns

[`Parser`](../wiki/parser#parsert)\<[`Parsed`](../wiki/parser#parsedt)\<`A`\> \| [`Parsed`](../wiki/parser#parsedt)\<`B`\>\>

parser matching either `a` or `b`.

#### Defined in

[either.ts:6](https://github.com/preludejs/parser/blob/master/src/either.ts#L6)
