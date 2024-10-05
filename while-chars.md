[Home](../wiki/Home) / while-chars

# while-chars

## References

### default

Renames and re-exports [whileChars](../wiki/while-chars#whilechars)

## Functions

### whileChars()

```ts
function whileChars(chars, min): t<string>
```

Matches any char listed in `chars` at least `min` (default `0`) times.

#### Parameters

| Parameter | Type | Default value |
| ------ | ------ | ------ |
| `chars` | `string` | `undefined` |
| `min` | `number` | `0` |

#### Returns

[`t`](../wiki/parser#tt)\<`string`\>

#### Defined in

[while-chars.ts:6](https://github.com/preludejs/parser/blob/master/src/while-chars.ts#L6)
