[Home](../wiki/Home) / first

# first

## References

### default

Renames and re-exports [first](../wiki/first#first)

## Functions

### first()

```ts
function first<T>(...parsers): T[number]
```

Union where first successful match is returned.

#### Type Parameters

| Type Parameter |
| ------ |
| `T` *extends* [`t`](../wiki/parser#tt)\<`unknown`\>[] |

#### Parameters

| Parameter | Type |
| ------ | ------ |
| ...`parsers` | `T` |

#### Returns

`T`\[`number`\]

#### Defined in

[first.ts:14](https://github.com/preludejs/parser/blob/master/src/first.ts#L14)
