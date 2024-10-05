[Home](../wiki/Home) / regexp

# regexp

## References

### default

Renames and re-exports [regexp](../wiki/regexp#regexp)

### re

Renames and re-exports [regexp](../wiki/regexp#regexp)

## Functions

### regexp()

```ts
function regexp(
   inputRe, 
   valueGroup, 
advanceGroup): t<string>
```

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `inputRe` | `RegExp` | `undefined` | regular expression to match. |
| `valueGroup` | `string` \| `number` | `0` | group to use as parsing result (default 0). |
| `advanceGroup` | `string` \| `number` | `0` | group to use to advance parser on successful match (default 0). |

#### Returns

[`t`](../wiki/parser#tt)\<`string`\>

parser consuming input matching provided regular expression.

#### Defined in

[regexp.ts:12](https://github.com/preludejs/parser/blob/master/src/regexp.ts#L12)
