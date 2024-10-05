[Home](../wiki/Home) / longest

# longest

## References

### default

Renames and re-exports [longest](../wiki/longest#longest)

### or

Renames and re-exports [longest](../wiki/longest#longest)

## Functions

### longest()

```ts
function longest<Parsers>(...parsers): t<Parsed<Parsers[number]>>
```

Matches longest successful result.

#### Type Parameters

| Type Parameter |
| ------ |
| `Parsers` *extends* [`t`](../wiki/parser#tt)\<`unknown`\>[] |

#### Parameters

| Parameter | Type |
| ------ | ------ |
| ...`parsers` | `Parsers` |

#### Returns

[`t`](../wiki/parser#tt)\<[`Parsed`](../wiki/parser#parsedt)\<`Parsers`\[`number`\]\>\>

#### See

longestReentrant for variant that can match recursive parsers.

#### Defined in

[longest.ts:8](https://github.com/preludejs/parser/blob/master/src/longest.ts#L8)
