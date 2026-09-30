[@chr33s/liquid](../wiki/globals) / TokenizationError

# Class: TokenizationError

Defined in: [util/error.ts:26](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/util/error.ts#L26)

## Extends

- [`LiquidError`](../wiki/Class.LiquidError)

## Constructors

### Constructor

> **new TokenizationError**(`message`, `token`): `TokenizationError`

Defined in: [util/error.ts:28](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/util/error.ts#L28)

#### Parameters

##### message

`string`

##### token

[`Token`](../wiki/Class.Token)

#### Returns

`TokenizationError`

#### Overrides

[`LiquidError`](../wiki/Class.LiquidError).[`constructor`](../wiki/Class.LiquidError#constructor)

## Properties

### code

> `readonly` **code**: `"TOKENIZATION_ERROR"` = `'TOKENIZATION_ERROR'`

Defined in: [util/error.ts:27](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/util/error.ts#L27)

#### Overrides

[`LiquidError`](../wiki/Class.LiquidError).[`code`](../wiki/Class.LiquidError#code)

***

### context

> **context**: `string` = `''`

Defined in: [util/error.ts:8](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/util/error.ts#L8)

#### Inherited from

[`LiquidError`](../wiki/Class.LiquidError).[`context`](../wiki/Class.LiquidError#context)

***

### originalError?

> `optional` **originalError?**: `Error`

Defined in: [util/error.ts:9](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/util/error.ts#L9)

#### Inherited from

[`LiquidError`](../wiki/Class.LiquidError).[`originalError`](../wiki/Class.LiquidError#originalerror)

***

### token

> **token**: [`Token`](../wiki/Class.Token)

Defined in: [util/error.ts:7](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/util/error.ts#L7)

#### Inherited from

[`LiquidError`](../wiki/Class.LiquidError).[`token`](../wiki/Class.LiquidError#token)

## Methods

### update()

> `protected` **update**(): `void`

Defined in: [util/error.ts:15](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/util/error.ts#L15)

#### Returns

`void`

#### Inherited from

[`LiquidError`](../wiki/Class.LiquidError).[`update`](../wiki/Class.LiquidError#update)

***

### is()

> `static` **is**(`obj`): `obj is LiquidError`

Defined in: [util/error.ts:21](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/util/error.ts#L21)

#### Parameters

##### obj

`unknown`

#### Returns

`obj is LiquidError`

#### Inherited from

[`LiquidError`](../wiki/Class.LiquidError).[`is`](../wiki/Class.LiquidError#is)
