[@chr33s/liquid](../wiki/globals) / [Internal](../wiki/Internal) / FilteredValueToken

# Class: FilteredValueToken

Defined in: [tokens/filtered-value-token.ts:11](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/filtered-value-token.ts#L11)

value expression with optional filters
e.g.
{% assign foo="bar" | append: "coo" %}

## Extends

- [`Token`](../wiki/Class.Token)

## Constructors

### Constructor

> **new FilteredValueToken**(`initial`, `filters`, `input`, `begin`, `end`, `file?`): `FilteredValueToken`

Defined in: [tokens/filtered-value-token.ts:12](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/filtered-value-token.ts#L12)

#### Parameters

##### initial

[`Expression`](../wiki/Class.Expression)

##### filters

[`FilterToken`](../wiki/Internal.Class.FilterToken)[]

##### input

`string`

##### begin

`number`

##### end

`number`

##### file?

`string`

#### Returns

`FilteredValueToken`

#### Overrides

[`Token`](../wiki/Class.Token).[`constructor`](../wiki/Class.Token#constructor)

## Properties

### begin

> **begin**: `number`

Defined in: [tokens/filtered-value-token.ts:16](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/filtered-value-token.ts#L16)

#### Inherited from

[`Token`](../wiki/Class.Token).[`begin`](../wiki/Class.Token#begin)

***

### end

> **end**: `number`

Defined in: [tokens/filtered-value-token.ts:17](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/filtered-value-token.ts#L17)

#### Inherited from

[`Token`](../wiki/Class.Token).[`end`](../wiki/Class.Token#end)

***

### file?

> `optional` **file?**: `string`

Defined in: [tokens/filtered-value-token.ts:18](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/filtered-value-token.ts#L18)

#### Inherited from

[`Token`](../wiki/Class.Token).[`file`](../wiki/Class.Token#file)

***

### filters

> **filters**: [`FilterToken`](../wiki/Internal.Class.FilterToken)[]

Defined in: [tokens/filtered-value-token.ts:14](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/filtered-value-token.ts#L14)

***

### initial

> **initial**: [`Expression`](../wiki/Class.Expression)

Defined in: [tokens/filtered-value-token.ts:13](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/filtered-value-token.ts#L13)

***

### input

> **input**: `string`

Defined in: [tokens/filtered-value-token.ts:15](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/filtered-value-token.ts#L15)

#### Inherited from

[`Token`](../wiki/Class.Token).[`input`](../wiki/Class.Token#input)

***

### kind

> **kind**: [`TokenKind`](../wiki/Enumeration.TokenKind)

Defined in: [tokens/token.ts:5](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/token.ts#L5)

#### Inherited from

[`Token`](../wiki/Class.Token).[`kind`](../wiki/Class.Token#kind)

## Methods

### getPosition()

> **getPosition**(): `number`[]

Defined in: [tokens/token.ts:14](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/token.ts#L14)

#### Returns

`number`[]

#### Inherited from

[`Token`](../wiki/Class.Token).[`getPosition`](../wiki/Class.Token#getposition)

***

### getText()

> **getText**(): `string`

Defined in: [tokens/token.ts:11](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/token.ts#L11)

#### Returns

`string`

#### Inherited from

[`Token`](../wiki/Class.Token).[`getText`](../wiki/Class.Token#gettext)

***

### size()

> **size**(): `number`

Defined in: [tokens/token.ts:24](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tokens/token.ts#L24)

#### Returns

`number`

#### Inherited from

[`Token`](../wiki/Class.Token).[`size`](../wiki/Class.Token#size)
