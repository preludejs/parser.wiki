[Home](../wiki/Home) / times

# times

## References

### default

Renames and re-exports [times](../wiki/times#times)

## Functions

### times()

```ts
function times<A>(n, parser): Parser<Parsed<A>[]>
```

#### Type Parameters

| Type Parameter |
| ------ |
| `A` *extends* [`Liftable`](../wiki/parser#liftablet) |

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `n` | `number` |
| `parser` | `A` |

#### Returns

[`Parser`](../wiki/parser#parsert)\<[`Parsed`](../wiki/parser#parsedt)\<`A`\>[]\>

#### Defined in

[times.ts:5](https://github.com/preludejs/parser/blob/master/src/times.ts#L5)
