[Home](../wiki/Home) / join

# join

## References

### default

Renames and re-exports [join](../wiki/join#join)

## Functions

### join()

```ts
function join(parser, separator): t<string>
```

Joins result array of optional strings into single string using separator (default empty string).

#### Parameters

| Parameter | Type | Default value |
| ------ | ------ | ------ |
| `parser` | [`t`](../wiki/parser#tt)\<(`undefined` \| `string`)[]\> | `undefined` |
| `separator` | `string` | `''` |

#### Returns

[`t`](../wiki/parser#tt)\<`string`\>

#### Defined in

[join.ts:5](https://github.com/preludejs/parser/blob/master/src/join.ts#L5)
