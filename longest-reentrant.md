[Home](../wiki/Home) / longest-reentrant

# longest-reentrant

## References

### default

Renames and re-exports [longestReentrant](../wiki/longest-reentrant#longestreentrant)

## Functions

### longestReentrant()

```ts
function longestReentrant<T>(...parsers): Parser<Parsed<T[number]>>
```

#### Type Parameters

| Type Parameter |
| ------ |
| `T` *extends* [`Liftable`](../wiki/parser#liftablet)[] |

#### Parameters

| Parameter | Type |
| ------ | ------ |
| ...`parsers` | `T` |

#### Returns

[`Parser`](../wiki/parser#parsert)\<[`Parsed`](../wiki/parser#parsedt)\<`T`\[`number`\]\>\>

#### Defined in

[longest-reentrant.ts:6](https://github.com/preludejs/parser/blob/master/src/longest-reentrant.ts#L6)
