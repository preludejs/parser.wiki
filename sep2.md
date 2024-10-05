[Home](../wiki/Home) / sep2

# sep2

## References

### default

Renames and re-exports [sep2](../wiki/sep2#sep2)

### separated2

Renames and re-exports [sep2](../wiki/sep2#sep2)

## Functions

### sep2()

```ts
function sep2<A>(separator, parser): t<A[]>
```

#### Type Parameters

| Type Parameter |
| ------ |
| `A` |

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `separator` | [`Liftable`](../wiki/parser#liftablet)\<`unknown`\> |
| `parser` | [`t`](../wiki/parser#tt)\<`A`\> |

#### Returns

[`t`](../wiki/parser#tt)\<`A`[]\>

parser that parses `parser` separated by `separator` at least once.

#### Defined in

[sep2.ts:9](https://github.com/preludejs/parser/blob/master/src/sep2.ts#L9)
