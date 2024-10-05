[Home](../wiki/Home) / lazy

# lazy

## References

### default

Renames and re-exports [lazy](../wiki/lazy#lazy)

## Functions

### lazy()

```ts
function lazy<P>(f): P
```

Memoizes parser, can be used for mutually recursive parsers.

#### Type Parameters

| Type Parameter |
| ------ |
| `P` *extends* [`t`](../wiki/parser#tt)\<`unknown`\> |

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `f` | () => `P` |

#### Returns

`P`

#### Defined in

[lazy.ts:4](https://github.com/preludejs/parser/blob/master/src/lazy.ts#L4)
