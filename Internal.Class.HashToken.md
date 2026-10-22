[@chr33s/liquid](../wiki/globals) / [Internal](../wiki/Internal) / HashToken

# Class: HashToken

Defined in: [tokens/hash-token.ts:6](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/tokens/hash-token.ts#L6)

## Extends

- [`Token`](../wiki/Class.Token)

## Constructors

### Constructor

> **new HashToken**(`input`, `begin`, `end`, `name`, `value?`, `file?`): `HashToken`

Defined in: [tokens/hash-token.ts:7](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/tokens/hash-token.ts#L7)

#### Parameters

##### input

`string`

##### begin

`number`

##### end

`number`

##### name

[`IdentifierToken`](../wiki/Internal.Class.IdentifierToken)

##### value?

[`ValueToken`](../wiki/TypeAlias.ValueToken)

##### file?

`string`

#### Returns

`HashToken`

#### Overrides

[`Token`](../wiki/Class.Token).[`constructor`](../wiki/Class.Token#constructor)

## Properties

### begin

> **begin**: `number`

Defined in: [tokens/hash-token.ts:9](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/tokens/hash-token.ts#L9)

#### Inherited from

[`Token`](../wiki/Class.Token).[`begin`](../wiki/Class.Token#begin)

***

### end

> **end**: `number`

Defined in: [tokens/hash-token.ts:10](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/tokens/hash-token.ts#L10)

#### Inherited from

[`Token`](../wiki/Class.Token).[`end`](../wiki/Class.Token#end)

***

### file?

> `optional` **file?**: `string`

Defined in: [tokens/hash-token.ts:13](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/tokens/hash-token.ts#L13)

#### Inherited from

[`Token`](../wiki/Class.Token).[`file`](../wiki/Class.Token#file)

***

### input

> **input**: `string`

Defined in: [tokens/hash-token.ts:8](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/tokens/hash-token.ts#L8)

#### Inherited from

[`Token`](../wiki/Class.Token).[`input`](../wiki/Class.Token#input)

***

### kind

> **kind**: [`TokenKind`](../wiki/Enumeration.TokenKind)

Defined in: [tokens/token.ts:5](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/tokens/token.ts#L5)

#### Inherited from

[`Token`](../wiki/Class.Token).[`kind`](../wiki/Class.Token#kind)

***

### name

> **name**: [`IdentifierToken`](../wiki/Internal.Class.IdentifierToken)

Defined in: [tokens/hash-token.ts:11](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/tokens/hash-token.ts#L11)

***

### value?

> `optional` **value?**: [`ValueToken`](../wiki/TypeAlias.ValueToken)

Defined in: [tokens/hash-token.ts:12](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/tokens/hash-token.ts#L12)

## Methods

### getPosition()

> **getPosition**(): `number`[]

Defined in: [tokens/token.ts:14](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/tokens/token.ts#L14)

#### Returns

`number`[]

#### Inherited from

[`Token`](../wiki/Class.Token).[`getPosition`](../wiki/Class.Token#getposition)

***

### getText()

> **getText**(): `string`

Defined in: [tokens/token.ts:11](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/tokens/token.ts#L11)

#### Returns

`string`

#### Inherited from

[`Token`](../wiki/Class.Token).[`getText`](../wiki/Class.Token#gettext)

***

### size()

> **size**(): `number`

Defined in: [tokens/token.ts:24](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/tokens/token.ts#L24)

#### Returns

`number`

#### Inherited from

[`Token`](../wiki/Class.Token).[`size`](../wiki/Class.Token#size)
