[Home](../wiki/Home) / char-range

# char-range

## References

### default

Renames and re-exports [charRange](../wiki/char-range#charrange)

## Functions

### charRange()

```ts
function charRange(ranges): t<string>
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `ranges` | `string` |

#### Returns

[`t`](../wiki/parser#tt)\<`string`\>

parser matching provided character `ranges`.

#### Example

```ts
charRange('09azAZ') // equivalent to /[0-9a-zA-Z]/ regexp.
```

#### Defined in

[char-range.ts:10](https://github.com/preludejs/parser/blob/master/src/char-range.ts#L10)
