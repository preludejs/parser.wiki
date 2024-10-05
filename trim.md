[Home](../wiki/Home) / trim

# trim

## References

### default

Renames and re-exports [trim](../wiki/trim#trim)

## Functions

### trim()

```ts
function trim(left, right): <A>(parser) => Parser<Parsed<A>>
```

#### Parameters

| Parameter | Type | Default value |
| ------ | ------ | ------ |
| `left` | [`Liftable`](../wiki/parser#liftablet) | `ws0` |
| `right` | [`Liftable`](../wiki/parser#liftablet) | `left` |

#### Returns

`Function`

parser with left (default [ws0](../wiki/ws0#ws0)) and right (default `left`) trim parsers.

##### Type Parameters

| Type Parameter |
| ------ |
| `A` *extends* [`Liftable`](../wiki/parser#liftablet) |

##### Parameters

| Parameter | Type |
| ------ | ------ |
| `parser` | `A` |

##### Returns

[`Parser`](../wiki/parser#parsert)\<[`Parsed`](../wiki/parser#parsedt)\<`A`\>\>

#### Defined in

[trim.ts:7](https://github.com/preludejs/parser/blob/master/src/trim.ts#L7)
