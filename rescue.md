[Home](../wiki/Home) / rescue

# rescue

## References

### default

Renames and re-exports [rescue](../wiki/rescue#rescue)

## Functions

### rescue()

```ts
function rescue<A, B>(parser, f): t<A | B>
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

[`t`](../wiki/parser#tt)\<`A` \| `B`\>

#### Defined in

[rescue.ts:5](https://github.com/preludejs/parser/blob/master/src/rescue.ts#L5)
