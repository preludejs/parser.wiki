[Home](../wiki/Home) / result

# result

## Type Aliases

### Fail

```ts
type Fail: {
  reader: t;
  reason: string;
  value: undefined;
};
```

Parsing failure with a reason.

#### Type declaration

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `reader` | [`t`](../wiki/reader#t) | [result.ts:12](https://github.com/preludejs/parser/blob/master/src/result.ts#L12) |
| `reason` | `string` | [result.ts:14](https://github.com/preludejs/parser/blob/master/src/result.ts#L14) |
| `value`? | `undefined` | [result.ts:13](https://github.com/preludejs/parser/blob/master/src/result.ts#L13) |

#### Defined in

[result.ts:11](https://github.com/preludejs/parser/blob/master/src/result.ts#L11)

***

### Ok\<T\>

```ts
type Ok<T>: {
  reader: t;
  reason: undefined;
  value: T;
};
```

Successful parsing result.

#### Type Parameters

| Type Parameter | Default type |
| ------ | ------ |
| `T` | `unknown` |

#### Type declaration

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `reader` | [`t`](../wiki/reader#t) | [result.ts:5](https://github.com/preludejs/parser/blob/master/src/result.ts#L5) |
| `reason`? | `undefined` | [result.ts:7](https://github.com/preludejs/parser/blob/master/src/result.ts#L7) |
| `value` | `T` | [result.ts:6](https://github.com/preludejs/parser/blob/master/src/result.ts#L6) |

#### Defined in

[result.ts:4](https://github.com/preludejs/parser/blob/master/src/result.ts#L4)

***

### Result\<T\>

```ts
type Result<T>: Ok<T> | Fail;
```

Parser result of some type (default `unknown`).

#### Type Parameters

| Type Parameter | Default type |
| ------ | ------ |
| `T` | `unknown` |

#### Defined in

[result.ts:18](https://github.com/preludejs/parser/blob/master/src/result.ts#L18)

***

### t\<T\>

```ts
type t<T>: Result<T>;
```

Parser result of some type (default `unknown`).

#### Type Parameters

| Type Parameter |
| ------ |
| `T` |

#### Defined in

[result.ts:23](https://github.com/preludejs/parser/blob/master/src/result.ts#L23)

## Functions

### eat()

```ts
function eat(reader, length): Ok<string>
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |
| `length` | `number` |

#### Returns

[`Ok`](../wiki/result#okt)\<`string`\>

consumes `length` number of characters from input, returning it as result value.

#### Defined in

[result.ts:40](https://github.com/preludejs/parser/blob/master/src/result.ts#L40)

***

### fail()

```ts
function fail(reader, reason): Fail
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) |
| `reason` | `string` |

#### Returns

[`Fail`](../wiki/result#fail)

failure result.

#### Defined in

[result.ts:45](https://github.com/preludejs/parser/blob/master/src/result.ts#L45)

***

### failed()

```ts
function failed(result): result is Fail
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `result` | [`Result`](../wiki/result#resultt)\<`unknown`\> |

#### Returns

`result is Fail`

`true` if result is a failure, `false` otherwise.

#### Defined in

[result.ts:35](https://github.com/preludejs/parser/blob/master/src/result.ts#L35)

***

### ok()

```ts
function ok<T>(
   reader, 
   value, 
advance): Ok<T>
```

#### Type Parameters

| Type Parameter |
| ------ |
| `T` |

#### Parameters

| Parameter | Type | Default value |
| ------ | ------ | ------ |
| `reader` | [`Reader`](../wiki/reader#reader) | `undefined` |
| `value` | `T` | `undefined` |
| `advance` | `number` | `0` |

#### Returns

[`Ok`](../wiki/result#okt)\<`T`\>

parsed result with provided value and optional reader advance.

#### Defined in

[result.ts:28](https://github.com/preludejs/parser/blob/master/src/result.ts#L28)
