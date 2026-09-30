[@chr33s/liquid](../wiki/globals) / Token

# Abstract Class: Token

Defined in: [tokens/token.ts:3](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/token.ts#L3)

## Extended by

- [`RangeToken`](../wiki/Interface.RangeToken)
- [`LiteralToken`](../wiki/Interface.LiteralToken)
- [`QuotedToken`](../wiki/Interface.QuotedToken)
- [`PropertyAccessToken`](../wiki/Interface.PropertyAccessToken)
- [`NumberToken`](../wiki/Interface.NumberToken)
- [`DelimitedToken`](../wiki/Internal.Class.DelimitedToken)
- [`OperatorToken`](../wiki/Internal.Class.OperatorToken)
- [`HTMLToken`](../wiki/Internal.Class.HTMLToken)
- [`IdentifierToken`](../wiki/Internal.Class.IdentifierToken)
- [`FilteredValueToken`](../wiki/Internal.Class.FilteredValueToken)
- [`FilterToken`](../wiki/Internal.Class.FilterToken)
- [`HashToken`](../wiki/Internal.Class.HashToken)

## Constructors

### Constructor

> **new Token**(`kind`, `input`, `begin`, `end`, `file?`): `Token`

Defined in: [tokens/token.ts:4](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/token.ts#L4)

#### Parameters

##### kind

[`TokenKind`](../wiki/Enumeration.TokenKind)

##### input

`string`

##### begin

`number`

##### end

`number`

##### file?

`string`

#### Returns

`Token`

## Properties

### begin

> **begin**: `number`

Defined in: [tokens/token.ts:7](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/token.ts#L7)

***

### end

> **end**: `number`

Defined in: [tokens/token.ts:8](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/token.ts#L8)

***

### file?

> `optional` **file?**: `string`

Defined in: [tokens/token.ts:9](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/token.ts#L9)

***

### input

> **input**: `string`

Defined in: [tokens/token.ts:6](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/token.ts#L6)

***

### kind

> **kind**: [`TokenKind`](../wiki/Enumeration.TokenKind)

Defined in: [tokens/token.ts:5](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/token.ts#L5)

## Methods

### getPosition()

> **getPosition**(): `number`[]

Defined in: [tokens/token.ts:14](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/token.ts#L14)

#### Returns

`number`[]

***

### getText()

> **getText**(): `string`

Defined in: [tokens/token.ts:11](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/token.ts#L11)

#### Returns

`string`

***

### size()

> **size**(): `number`

Defined in: [tokens/token.ts:24](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/token.ts#L24)

#### Returns

`number`
