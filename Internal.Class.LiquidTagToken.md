[@chr33s/liquid](../wiki/globals) / [Internal](../wiki/Internal) / LiquidTagToken

# Class: LiquidTagToken

Defined in: [tokens/liquid-tag-token.ts:8](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/liquid-tag-token.ts#L8)

LiquidTagToken is different from TagToken by not having delimiters `{%` or `%}`

## Extends

- [`DelimitedToken`](../wiki/Internal.Class.DelimitedToken)

## Constructors

### Constructor

> **new LiquidTagToken**(`input`, `begin`, `end`, `options`, `file?`): `LiquidTagToken`

Defined in: [tokens/liquid-tag-token.ts:11](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/liquid-tag-token.ts#L11)

#### Parameters

##### input

`string`

##### begin

`number`

##### end

`number`

##### options

[`NormalizedFullOptions`](../wiki/Internal.Interface.NormalizedFullOptions)

##### file?

`string`

#### Returns

`LiquidTagToken`

#### Overrides

[`DelimitedToken`](../wiki/Internal.Class.DelimitedToken).[`constructor`](../wiki/Internal.Class.DelimitedToken#constructor)

## Properties

### begin

> **begin**: `number`

Defined in: [tokens/token.ts:7](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/token.ts#L7)

#### Inherited from

[`DelimitedToken`](../wiki/Internal.Class.DelimitedToken).[`begin`](../wiki/Internal.Class.DelimitedToken#begin)

***

### contentRange

> **contentRange**: \[`number`, `number`\]

Defined in: [tokens/delimited-token.ts:8](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/delimited-token.ts#L8)

#### Inherited from

[`DelimitedToken`](../wiki/Internal.Class.DelimitedToken).[`contentRange`](../wiki/Internal.Class.DelimitedToken#contentrange)

***

### end

> **end**: `number`

Defined in: [tokens/token.ts:8](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/token.ts#L8)

#### Inherited from

[`DelimitedToken`](../wiki/Internal.Class.DelimitedToken).[`end`](../wiki/Internal.Class.DelimitedToken#end)

***

### file?

> `optional` **file?**: `string`

Defined in: [tokens/token.ts:9](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/token.ts#L9)

#### Inherited from

[`DelimitedToken`](../wiki/Internal.Class.DelimitedToken).[`file`](../wiki/Internal.Class.DelimitedToken#file)

***

### input

> **input**: `string`

Defined in: [tokens/token.ts:6](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/token.ts#L6)

#### Inherited from

[`DelimitedToken`](../wiki/Internal.Class.DelimitedToken).[`input`](../wiki/Internal.Class.DelimitedToken#input)

***

### kind

> **kind**: [`TokenKind`](../wiki/Enumeration.TokenKind)

Defined in: [tokens/token.ts:5](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/token.ts#L5)

#### Inherited from

[`DelimitedToken`](../wiki/Internal.Class.DelimitedToken).[`kind`](../wiki/Internal.Class.DelimitedToken#kind)

***

### name

> **name**: `string`

Defined in: [tokens/liquid-tag-token.ts:9](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/liquid-tag-token.ts#L9)

***

### tokenizer

> **tokenizer**: [`Tokenizer`](../wiki/Class.Tokenizer)

Defined in: [tokens/liquid-tag-token.ts:10](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/liquid-tag-token.ts#L10)

***

### trimLeft

> **trimLeft**: `boolean` = `false`

Defined in: [tokens/delimited-token.ts:6](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/delimited-token.ts#L6)

#### Inherited from

[`DelimitedToken`](../wiki/Internal.Class.DelimitedToken).[`trimLeft`](../wiki/Internal.Class.DelimitedToken#trimleft)

***

### trimRight

> **trimRight**: `boolean` = `false`

Defined in: [tokens/delimited-token.ts:7](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/delimited-token.ts#L7)

#### Inherited from

[`DelimitedToken`](../wiki/Internal.Class.DelimitedToken).[`trimRight`](../wiki/Internal.Class.DelimitedToken#trimright)

## Accessors

### args

#### Get Signature

> **get** **args**(): `string`

Defined in: [tokens/liquid-tag-token.ts:19](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/liquid-tag-token.ts#L19)

##### Returns

`string`

***

### content

#### Get Signature

> **get** **content**(): `string`

Defined in: [tokens/delimited-token.ts:32](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/delimited-token.ts#L32)

##### Returns

`string`

#### Inherited from

[`DelimitedToken`](../wiki/Internal.Class.DelimitedToken).[`content`](../wiki/Internal.Class.DelimitedToken#content)

## Methods

### getPosition()

> **getPosition**(): `number`[]

Defined in: [tokens/token.ts:14](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/token.ts#L14)

#### Returns

`number`[]

#### Inherited from

[`DelimitedToken`](../wiki/Internal.Class.DelimitedToken).[`getPosition`](../wiki/Internal.Class.DelimitedToken#getposition)

***

### getText()

> **getText**(): `string`

Defined in: [tokens/token.ts:11](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/token.ts#L11)

#### Returns

`string`

#### Inherited from

[`DelimitedToken`](../wiki/Internal.Class.DelimitedToken).[`getText`](../wiki/Internal.Class.DelimitedToken#gettext)

***

### size()

> **size**(): `number`

Defined in: [tokens/token.ts:24](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/token.ts#L24)

#### Returns

`number`

#### Inherited from

[`DelimitedToken`](../wiki/Internal.Class.DelimitedToken).[`size`](../wiki/Internal.Class.DelimitedToken#size)
