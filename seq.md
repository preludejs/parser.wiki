[Home](../wiki/Home) / seq

# seq

## References

### default

Renames and re-exports [seq](../wiki/seq#seq)

### sequence

Renames and re-exports [seq](../wiki/seq#seq)

## Functions

### seq()

```ts
function seq<T>(...parsers): Parser<{ [K in keyof T]: Parsed<T[K]> }>
```

#### Type Parameters

| Type Parameter |
| ------ |
| `T` *extends* [`Liftable`](../wiki/parser#liftablet)[] |

#### Parameters

| Parameter | Type |
| ------ | ------ |
| ...`parsers` | `T` |

#### Returns

[`Parser`](../wiki/parser#parsert)\<`{ [K in keyof T]: Parsed<T[K]> }`\>

parser matching each provided parsers in sequence.

#### Defined in

[seq.ts:6](https://github.com/preludejs/parser/blob/master/src/seq.ts#L6)
