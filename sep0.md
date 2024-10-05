[Home](../wiki/Home) / sep0

# sep0

## References

### default

Renames and re-exports [sep0](../wiki/sep0#sep0)

### separated0

Renames and re-exports [sep0](../wiki/sep0#sep0)

## Functions

### sep0()

```ts
function sep0<A>(separator, parser): Parser<A[]>
```

Parses `parser` zero or more separated elements.
Potentially non-advancing parser.

#### Type Parameters

| Type Parameter |
| ------ |
| `A` |

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `separator` | [`Liftable`](../wiki/parser#liftablet) |  |
| `parser` | [`Parser`](../wiki/parser#parsert)\<`A`\> |  |

#### Returns

[`Parser`](../wiki/parser#parsert)\<`A`[]\>

#### Defined in

[sep0.ts:14](https://github.com/preludejs/parser/blob/master/src/sep0.ts#L14)
