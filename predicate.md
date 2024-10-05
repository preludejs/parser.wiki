[Home](../wiki/Home) / predicate

# predicate

## References

### default

Renames and re-exports [predicate](../wiki/predicate#predicate)

### pred

Renames and re-exports [predicate](../wiki/predicate#predicate)

## Functions

### predicate()

```ts
function predicate<T>(
   parser, 
   f, 
reason): (reader) => Fail | Ok<T>
```

Validates result with provided predicate.

#### Type Parameters

| Type Parameter |
| ------ |
| `T` |

#### Parameters

| Parameter | Type | Default value |
| ------ | ------ | ------ |
| `parser` | [`t`](../wiki/parser#tt)\<`T`\> | `undefined` |
| `f` | (`value`) => `boolean` | `undefined` |
| `reason` | `string` | `'condition not met'` |

#### Returns

`Function`

##### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |

##### Returns

[`Fail`](../wiki/result#fail) \| [`Ok`](../wiki/result#okt)\<`T`\>

#### Defined in

[predicate.ts:6](https://github.com/preludejs/parser/blob/master/src/predicate.ts#L6)
