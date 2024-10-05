[Home](../wiki/Home) / first-exhaustive

# first-exhaustive

## References

### default

Renames and re-exports [firstExhaustive](../wiki/first-exhaustive#firstexhaustive)

### exhaustiveOr

Renames and re-exports [firstExhaustive](../wiki/first-exhaustive#firstexhaustive)

### exhaustiveUnion

Renames and re-exports [firstExhaustive](../wiki/first-exhaustive#firstexhaustive)

## Functions

### firstExhaustive()

```ts
function firstExhaustive<Parsers>(...parsers): Parser<Parsed<Parsers[number]>>
```

#### Type Parameters

| Type Parameter |
| ------ |
| `Parsers` *extends* [`Liftable`](../wiki/parser#liftablet)[] |

#### Parameters

| Parameter | Type |
| ------ | ------ |
| ...`parsers` | `Parsers` |

#### Returns

[`Parser`](../wiki/parser#parsert)\<[`Parsed`](../wiki/parser#parsedt)\<`Parsers`\[`number`\]\>\>

#### Defined in

[first-exhaustive.ts:7](https://github.com/preludejs/parser/blob/master/src/first-exhaustive.ts#L7)
