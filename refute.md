[Home](../wiki/Home) / refute

# refute

## References

### default

Renames and re-exports [refute](../wiki/refute#refute)

## Functions

### refute()

```ts
function refute<A>(
   parser, 
   f, 
reason): t<A>
```

#### Type Parameters

| Type Parameter |
| ------ |
| `A` |

#### Parameters

| Parameter | Type | Default value |
| ------ | ------ | ------ |
| `parser` | [`t`](../wiki/parser#tt)\<`A`\> | `undefined` |
| `f` | [`t`](../wiki/prelude-refute#tt)\<`A`\> | `undefined` |
| `reason` | (`failure`) => `string` | `Refute.reasonWithReceived` |

#### Returns

[`t`](../wiki/parser#tt)\<`A`\>

#### Defined in

[refute.ts:6](https://github.com/preludejs/parser/blob/master/src/refute.ts#L6)
