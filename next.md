[Home](../wiki/Home) / next

# next

## References

### default

Renames and re-exports [next](../wiki/next#next)

## Functions

### next()

```ts
function next<T>(parser): t<Parsed<T>>
```

Tries to next match for provided parser.

#### Type Parameters

| Type Parameter |
| ------ |
| `T` *extends* [`Liftable`](../wiki/parser#liftablet)\<`unknown`\> |

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `parser` | `T` |

#### Returns

[`t`](../wiki/parser#tt)\<[`Parsed`](../wiki/parser#parsedt)\<`T`\>\>

#### See

 - [all](../wiki/all) to list all matches.
 - [until](../wiki/until) to access head and tail of match.

#### Defined in

[next.ts:11](https://github.com/preludejs/parser/blob/master/src/next.ts#L11)
