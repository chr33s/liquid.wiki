[@chr33s/liquid](../wiki/globals) / [Internal](../wiki/Internal) / OutputToken

# Class: OutputToken

Defined in: [tokens/output-token.ts:5](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/tokens/output-token.ts#L5)

## Extends

- [`DelimitedToken`](../wiki/Internal.Class.DelimitedToken)

## Constructors

### Constructor

> **new OutputToken**(`input`, `begin`, `end`, `options`, `file?`): `OutputToken`

Defined in: [tokens/output-token.ts:6](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/tokens/output-token.ts#L6)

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

`OutputToken`

#### Overrides

[`DelimitedToken`](../wiki/Internal.Class.DelimitedToken).[`constructor`](../wiki/Internal.Class.DelimitedToken#constructor)

## Properties

### begin

> **begin**: `number`

Defined in: [tokens/token.ts:7](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/tokens/token.ts#L7)

#### Inherited from

[`DelimitedToken`](../wiki/Internal.Class.DelimitedToken).[`begin`](../wiki/Internal.Class.DelimitedToken#begin)

***

### contentRange

> **contentRange**: \[`number`, `number`\]

Defined in: [tokens/delimited-token.ts:8](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/tokens/delimited-token.ts#L8)

#### Inherited from

[`LiquidTagToken`](../wiki/Internal.Class.LiquidTagToken).[`contentRange`](../wiki/Internal.Class.LiquidTagToken#contentrange)

***

### end

> **end**: `number`

Defined in: [tokens/token.ts:8](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/tokens/token.ts#L8)

#### Inherited from

[`DelimitedToken`](../wiki/Internal.Class.DelimitedToken).[`end`](../wiki/Internal.Class.DelimitedToken#end)

***

### file?

> `optional` **file?**: `string`

Defined in: [tokens/token.ts:9](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/tokens/token.ts#L9)

#### Inherited from

[`DelimitedToken`](../wiki/Internal.Class.DelimitedToken).[`file`](../wiki/Internal.Class.DelimitedToken#file)

***

### input

> **input**: `string`

Defined in: [tokens/token.ts:6](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/tokens/token.ts#L6)

#### Inherited from

[`DelimitedToken`](../wiki/Internal.Class.DelimitedToken).[`input`](../wiki/Internal.Class.DelimitedToken#input)

***

### kind

> **kind**: [`TokenKind`](../wiki/Enumeration.TokenKind)

Defined in: [tokens/token.ts:5](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/tokens/token.ts#L5)

#### Inherited from

[`DelimitedToken`](../wiki/Internal.Class.DelimitedToken).[`kind`](../wiki/Internal.Class.DelimitedToken#kind)

***

### trimLeft

> **trimLeft**: `boolean` = `false`

Defined in: [tokens/delimited-token.ts:6](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/tokens/delimited-token.ts#L6)

#### Inherited from

[`LiquidTagToken`](../wiki/Internal.Class.LiquidTagToken).[`trimLeft`](../wiki/Internal.Class.LiquidTagToken#trimleft)

***

### trimRight

> **trimRight**: `boolean` = `false`

Defined in: [tokens/delimited-token.ts:7](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/tokens/delimited-token.ts#L7)

#### Inherited from

[`LiquidTagToken`](../wiki/Internal.Class.LiquidTagToken).[`trimRight`](../wiki/Internal.Class.LiquidTagToken#trimright)

## Accessors

### content

#### Get Signature

> **get** **content**(): `string`

Defined in: [tokens/delimited-token.ts:32](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/tokens/delimited-token.ts#L32)

##### Returns

`string`

#### Inherited from

[`LiquidTagToken`](../wiki/Internal.Class.LiquidTagToken).[`content`](../wiki/Internal.Class.LiquidTagToken#content)

## Methods

### getPosition()

> **getPosition**(): `number`[]

Defined in: [tokens/token.ts:14](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/tokens/token.ts#L14)

#### Returns

`number`[]

#### Inherited from

[`DelimitedToken`](../wiki/Internal.Class.DelimitedToken).[`getPosition`](../wiki/Internal.Class.DelimitedToken#getposition)

***

### getText()

> **getText**(): `string`

Defined in: [tokens/token.ts:11](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/tokens/token.ts#L11)

#### Returns

`string`

#### Inherited from

[`DelimitedToken`](../wiki/Internal.Class.DelimitedToken).[`getText`](../wiki/Internal.Class.DelimitedToken#gettext)

***

### size()

> **size**(): `number`

Defined in: [tokens/token.ts:24](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/tokens/token.ts#L24)

#### Returns

`number`

#### Inherited from

[`DelimitedToken`](../wiki/Internal.Class.DelimitedToken).[`size`](../wiki/Internal.Class.DelimitedToken#size)
