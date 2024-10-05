[Home](../wiki/Home) / first-literal

# first-literal

## Functions

### firstLiteral()

```ts
function firstLiteral<T>(...literals): t<T>
```

#### Type Parameters

| Type Parameter |
| ------ |
| `T` *extends* `string` |

#### Parameters

| Parameter | Type |
| ------ | ------ |
| ...`literals` | `T`[] |

#### Returns

[`t`](../wiki/parser#tt)\<`T`\>

parser succeeding on the first matched literal.

#### Defined in

[first-literal.ts:6](https://github.com/preludejs/parser/blob/master/src/first-literal.ts#L6)
