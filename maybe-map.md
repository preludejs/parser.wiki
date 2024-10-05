[Home](../wiki/Home) / maybe-map

# maybe-map

## References

### default

Renames and re-exports [maybeMap](../wiki/maybe-map#maybemap)

## Functions

### maybeMap()

```ts
function maybeMap<A, B>(parser, f): t<B>
```

#### Type Parameters

| Type Parameter |
| ------ |
| `A` |
| `B` |

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `parser` | [`t`](../wiki/parser#tt)\<`A`\> |
| `f` | (`result`) => [`t`](../wiki/result#tt)\<`B`\> |

#### Returns

[`t`](../wiki/parser#tt)\<`B`\>

#### Defined in

[maybe-map.ts:5](https://github.com/preludejs/parser/blob/master/src/maybe-map.ts#L5)
