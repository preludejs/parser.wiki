[Home](../wiki/Home) / prelude-refute

# prelude-refute

## Type Aliases

### Fail

```ts
type Fail: {
  reason: string;
  received: unknown;
  status: "refuted";
};
```

#### Type declaration

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `reason` | `string` | [prelude-refute.ts:10](https://github.com/preludejs/parser/blob/master/src/prelude-refute.ts#L10) |
| `received` | `unknown` | [prelude-refute.ts:11](https://github.com/preludejs/parser/blob/master/src/prelude-refute.ts#L11) |
| `status` | `"refuted"` | [prelude-refute.ts:9](https://github.com/preludejs/parser/blob/master/src/prelude-refute.ts#L9) |

#### Defined in

[prelude-refute.ts:8](https://github.com/preludejs/parser/blob/master/src/prelude-refute.ts#L8)

***

### Ok\<T\>

```ts
type Ok<T>: {
  status: "ok";
  value: T;
};
```

#### Type Parameters

| Type Parameter |
| ------ |
| `T` |

#### Type declaration

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `status` | `"ok"` | [prelude-refute.ts:4](https://github.com/preludejs/parser/blob/master/src/prelude-refute.ts#L4) |
| `value` | `T` | [prelude-refute.ts:5](https://github.com/preludejs/parser/blob/master/src/prelude-refute.ts#L5) |

#### Defined in

[prelude-refute.ts:3](https://github.com/preludejs/parser/blob/master/src/prelude-refute.ts#L3)

***

### Refute()\<T\>

```ts
type Refute<T>: (value) => Result<T>;
```

#### Type Parameters

| Type Parameter |
| ------ |
| `T` |

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `value` | `unknown` |

#### Returns

[`Result`](../wiki/prelude-refute#resultt)\<`T`\>

#### Defined in

[prelude-refute.ts:18](https://github.com/preludejs/parser/blob/master/src/prelude-refute.ts#L18)

***

### Result\<T\>

```ts
type Result<T>: Ok<T> | Fail;
```

#### Type Parameters

| Type Parameter | Default type |
| ------ | ------ |
| `T` | `unknown` |

#### Defined in

[prelude-refute.ts:14](https://github.com/preludejs/parser/blob/master/src/prelude-refute.ts#L14)

***

### t\<T\>

```ts
type t<T>: Refute<T>;
```

#### Type Parameters

| Type Parameter |
| ------ |
| `T` |

#### Defined in

[prelude-refute.ts:22](https://github.com/preludejs/parser/blob/master/src/prelude-refute.ts#L22)

## Functions

### failed()

```ts
function failed(result): result is Fail
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `result` | [`Result`](../wiki/prelude-refute#resultt)\<`unknown`\> |

#### Returns

`result is Fail`

`true` if provided `result` is failure, `false` otherwise.

#### Defined in

[prelude-refute.ts:27](https://github.com/preludejs/parser/blob/master/src/prelude-refute.ts#L27)

***

### reasonWithoutReceived()

```ts
function reasonWithoutReceived(failure): string
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `failure` | [`Fail`](../wiki/prelude-refute#fail) |

#### Returns

`string`

failure reason without inspecting received value.

#### Defined in

[prelude-refute.ts:32](https://github.com/preludejs/parser/blob/master/src/prelude-refute.ts#L32)

***

### reasonWithReceived()

```ts
function reasonWithReceived(failure): string
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `failure` | [`Fail`](../wiki/prelude-refute#fail) |

#### Returns

`string`

failure reason with inspecting received value.

#### Defined in

[prelude-refute.ts:37](https://github.com/preludejs/parser/blob/master/src/prelude-refute.ts#L37)
