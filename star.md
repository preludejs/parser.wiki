[Home](../wiki/Home) / star

# star

## References

### default

Renames and re-exports [star](../wiki/star#star)

## Functions

### star()

```ts
function star<A>(parser, min): Parser<Parsed<A>[]>
```

#### Type Parameters

| Type Parameter |
| ------ |
| `A` *extends* [`Liftable`](../wiki/parser#liftablet) |

#### Parameters

| Parameter | Type | Default value |
| ------ | ------ | ------ |
| `parser` | `A` | `undefined` |
| `min` | `number` | `0` |

#### Returns

[`Parser`](../wiki/parser#parsert)\<[`Parsed`](../wiki/parser#parsedt)\<`A`\>[]\>

parser matching at least `min` (default 0) times `a` parser.

#### Defined in

[star.ts:6](https://github.com/preludejs/parser/blob/master/src/star.ts#L6)
