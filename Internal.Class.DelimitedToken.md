[@chr33s/liquid](../wiki/globals) / [Internal](../wiki/Internal) / DelimitedToken

# Abstract Class: DelimitedToken

Defined in: [tokens/delimited-token.ts:5](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/tokens/delimited-token.ts#L5)

## Extends

- [`Token`](../wiki/Class.Token)

## Extended by

- [`TagToken`](../wiki/Class.TagToken)
- [`OutputToken`](../wiki/Internal.Class.OutputToken)
- [`LiquidTagToken`](../wiki/Internal.Class.LiquidTagToken)

## Constructors

### Constructor

> **new DelimitedToken**(`kind`, `__namedParameters`, `input`, `begin`, `end`, `trimLeft`, `trimRight`, `file?`): `DelimitedToken`

Defined in: [tokens/delimited-token.ts:9](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/tokens/delimited-token.ts#L9)

#### Parameters

##### kind

[`TokenKind`](../wiki/Enumeration.TokenKind)

##### \_\_namedParameters

\[`number`, `number`\]

##### input

`string`

##### begin

`number`

##### end

`number`

##### trimLeft

`boolean`

##### trimRight

`boolean`

##### file?

`string`

#### Returns

`DelimitedToken`

#### Overrides

[`Token`](../wiki/Class.Token).[`constructor`](../wiki/Class.Token#constructor)

## Properties

### begin

> **begin**: `number`

Defined in: [tokens/token.ts:7](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/tokens/token.ts#L7)

#### Inherited from

[`Token`](../wiki/Class.Token).[`begin`](../wiki/Class.Token#begin)

***

### contentRange

> **contentRange**: \[`number`, `number`\]

Defined in: [tokens/delimited-token.ts:8](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/tokens/delimited-token.ts#L8)

***

### end

> **end**: `number`

Defined in: [tokens/token.ts:8](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/tokens/token.ts#L8)

#### Inherited from

[`Token`](../wiki/Class.Token).[`end`](../wiki/Class.Token#end)

***

### file?

> `optional` **file?**: `string`

Defined in: [tokens/token.ts:9](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/tokens/token.ts#L9)

#### Inherited from

[`Token`](../wiki/Class.Token).[`file`](../wiki/Class.Token#file)

***

### input

> **input**: `string`

Defined in: [tokens/token.ts:6](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/tokens/token.ts#L6)

#### Inherited from

[`Token`](../wiki/Class.Token).[`input`](../wiki/Class.Token#input)

***

### kind

> **kind**: [`TokenKind`](../wiki/Enumeration.TokenKind)

Defined in: [tokens/token.ts:5](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/tokens/token.ts#L5)

#### Inherited from

[`Token`](../wiki/Class.Token).[`kind`](../wiki/Class.Token#kind)

***

### trimLeft

> **trimLeft**: `boolean` = `false`

Defined in: [tokens/delimited-token.ts:6](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/tokens/delimited-token.ts#L6)

***

### trimRight

> **trimRight**: `boolean` = `false`

Defined in: [tokens/delimited-token.ts:7](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/tokens/delimited-token.ts#L7)

## Accessors

### content

#### Get Signature

> **get** **content**(): `string`

Defined in: [tokens/delimited-token.ts:32](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/tokens/delimited-token.ts#L32)

##### Returns

`string`

## Methods

### getPosition()

> **getPosition**(): `number`[]

Defined in: [tokens/token.ts:14](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/tokens/token.ts#L14)

#### Returns

`number`[]

#### Inherited from

[`Token`](../wiki/Class.Token).[`getPosition`](../wiki/Class.Token#getposition)

***

### getText()

> **getText**(): `string`

Defined in: [tokens/token.ts:11](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/tokens/token.ts#L11)

#### Returns

`string`

#### Inherited from

[`Token`](../wiki/Class.Token).[`getText`](../wiki/Class.Token#gettext)

***

### size()

> **size**(): `number`

Defined in: [tokens/token.ts:24](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/tokens/token.ts#L24)

#### Returns

`number`

#### Inherited from

[`Token`](../wiki/Class.Token).[`size`](../wiki/Class.Token#size)
