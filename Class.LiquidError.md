[@chr33s/liquid](../wiki/globals) / LiquidError

# Abstract Class: LiquidError

Defined in: [util/error.ts:5](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/util/error.ts#L5)

## Extends

- `Error`

## Extended by

- [`ParseError`](../wiki/Class.ParseError)
- [`RenderError`](../wiki/Class.RenderError)
- [`UndefinedVariableError`](../wiki/Class.UndefinedVariableError)
- [`TokenizationError`](../wiki/Class.TokenizationError)
- [`LiquidErrors`](../wiki/Class.LiquidErrors)

## Constructors

### Constructor

> **new LiquidError**(`err`, `token`): `LiquidError`

Defined in: [util/error.ts:10](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/util/error.ts#L10)

#### Parameters

##### err

`string` \| `Error`

##### token

[`Token`](../wiki/Class.Token)

#### Returns

`LiquidError`

#### Overrides

`Error.constructor`

## Properties

### code

> `abstract` `readonly` **code**: `string`

Defined in: [util/error.ts:6](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/util/error.ts#L6)

***

### context

> **context**: `string` = `''`

Defined in: [util/error.ts:8](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/util/error.ts#L8)

***

### originalError?

> `optional` **originalError?**: `Error`

Defined in: [util/error.ts:9](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/util/error.ts#L9)

***

### token

> **token**: [`Token`](../wiki/Class.Token)

Defined in: [util/error.ts:7](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/util/error.ts#L7)

## Methods

### update()

> `protected` **update**(): `void`

Defined in: [util/error.ts:15](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/util/error.ts#L15)

#### Returns

`void`

***

### is()

> `static` **is**(`obj`): `obj is LiquidError`

Defined in: [util/error.ts:21](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/util/error.ts#L21)

#### Parameters

##### obj

`unknown`

#### Returns

`obj is LiquidError`
