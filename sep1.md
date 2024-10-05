[Home](../wiki/Home) / sep1

# sep1

## References

### default

Renames and re-exports [sep1](../wiki/sep1#sep1)

### separated1

Renames and re-exports [sep1](../wiki/sep1#sep1)

## Functions

### sep1()

```ts
function sep1<A>(separator, parser): Parser<A[]>
```

#### Type Parameters

| Type Parameter |
| ------ |
| `A` |

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `separator` | [`Liftable`](../wiki/parser#liftablet) |
| `parser` | [`Parser`](../wiki/parser#parsert)\<`A`\> |

#### Returns

[`Parser`](../wiki/parser#parsert)\<`A`[]\>

parser that parses `parser` separated by `separator` at least once.

#### Defined in

[sep1.ts:9](https://github.com/preludejs/parser/blob/master/src/sep1.ts#L9)
