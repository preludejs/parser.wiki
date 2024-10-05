[Home](../wiki/Home) / while-not-chars

# while-not-chars

## References

### default

Renames and re-exports [whileNotChars](../wiki/while-not-chars#whilenotchars)

## Functions

### whileNotChars()

```ts
function whileNotChars(chars, min): t<string>
```

Advances while next character is not listed in `chars`.

Parser must match at least `min` (default `0`) characters to succeed.

#### Parameters

| Parameter | Type | Default value |
| ------ | ------ | ------ |
| `chars` | `string` | `undefined` |
| `min` | `number` | `0` |

#### Returns

[`t`](../wiki/parser#tt)\<`string`\>

#### Defined in

[while-not-chars.ts:10](https://github.com/preludejs/parser/blob/master/src/while-not-chars.ts#L10)
