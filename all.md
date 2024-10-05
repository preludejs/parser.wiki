[Home](../wiki/Home) / all

# all

## References

### default

Renames and re-exports [all](../wiki/all#all)

## Functions

### all()

```ts
function all<T>(parser): (reader) => Ok<T[]>
```

Scans for all occurrences of parser matches.

Always consumes reader until end.

#### Type Parameters

| Type Parameter |
| ------ |
| `T` |

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `parser` | [`t`](../wiki/parser#tt)\<`T`\> |

#### Returns

`Function`

##### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

##### Returns

[`Ok`](../wiki/result#okt)\<`T`[]\>

#### Defined in

[all.ts:11](https://github.com/preludejs/parser/blob/master/src/all.ts#L11)
