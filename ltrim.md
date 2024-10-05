[Home](../wiki/Home) / ltrim

# ltrim

## References

### default

Renames and re-exports [ltrim](../wiki/ltrim#ltrim)

## Functions

### ltrim()

```ts
function ltrim(left): <A>(a) => t<A>
```

#### Parameters

| Parameter | Type | Default value |
| ------ | ------ | ------ |
| `left` | [`Liftable`](../wiki/parser#liftablet)\<`unknown`\> | `ws0` |

#### Returns

`Function`

parser with left (default [ws0](../wiki/ws0#ws0)) trim parser.

##### Type Parameters

| Type Parameter |
| ------ |
| `A` |

##### Parameters

| Parameter | Type |
| ------ | ------ |
| `a` | [`t`](../wiki/parser#tt)\<`A`\> |

##### Returns

[`t`](../wiki/parser#tt)\<`A`\>

#### Defined in

[ltrim.ts:7](https://github.com/preludejs/parser/blob/master/src/ltrim.ts#L7)
