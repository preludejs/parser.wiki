[Home](../wiki/Home) / right

# right

## References

### default

Renames and re-exports [right](../wiki/right#right)

## Functions

### right()

```ts
function right<T>(a, b): t<Parsed<T>>
```

#### Type Parameters

| Type Parameter |
| ------ |
| `T` *extends* [`Liftable`](../wiki/parser#liftablet)\<`unknown`\> |

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `a` | [`Liftable`](../wiki/parser#liftablet)\<`unknown`\> |
| `b` | `T` |

#### Returns

[`t`](../wiki/parser#tt)\<[`Parsed`](../wiki/parser#parsedt)\<`T`\>\>

`b` after successful `a` and `b` sequence match.

#### Defined in

[right.ts:7](https://github.com/preludejs/parser/blob/master/src/right.ts#L7)
