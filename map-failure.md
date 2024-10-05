[Home](../wiki/Home) / map-failure

# map-failure

## References

### default

Renames and re-exports [mapFailure](../wiki/map-failure#mapfailure)

## Functions

### mapFailure()

```ts
function mapFailure<A>(parser, f): t<A>
```

#### Type Parameters

| Type Parameter |
| ------ |
| `A` |

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `parser` | [`t`](../wiki/parser#tt)\<`A`\> |
| `f` | (`result`) => [`Fail`](../wiki/result#fail) |

#### Returns

[`t`](../wiki/parser#tt)\<`A`\>

#### Defined in

[map-failure.ts:5](https://github.com/preludejs/parser/blob/master/src/map-failure.ts#L5)
