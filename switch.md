[Home](../wiki/Home) / switch

# switch

## References

### default

Renames and re-exports [switch](../wiki/switch#switch)

## Functions

### switch()

```ts
function switch<T>(__namedParameters): t<Parsed<T[keyof T]>>
```

#### Type Parameters

| Type Parameter |
| ------ |
| `T` *extends* `Record`\<`string`, [`t`](../wiki/parser#tt)\<`unknown`\>\> |

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `__namedParameters` | `T` |

#### Returns

[`t`](../wiki/parser#tt)\<[`Parsed`](../wiki/parser#parsedt)\<`T`\[keyof `T`\]\>\>

#### Defined in

[switch.ts:7](https://github.com/preludejs/parser/blob/master/src/switch.ts#L7)
