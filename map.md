[Home](../wiki/Home) / map

# map

## References

### default

Renames and re-exports [map](../wiki/map#map)

## Functions

### map()

```ts
function map<A, B>(parser, f): Parser<B>
```

#### Type Parameters

| Type Parameter |
| ------ |
| `A` *extends* [`Liftable`](../wiki/parser#liftablet) |
| `B` |

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `parser` | `A` |
| `f` | (`value`) => `B` |

#### Returns

[`Parser`](../wiki/parser#parsert)\<`B`\>

#### Defined in

[map.ts:5](https://github.com/preludejs/parser/blob/master/src/map.ts#L5)
