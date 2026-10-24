[@chr33s/liquid](../wiki/globals) / RangeToken

# Interface: RangeToken

Defined in: [tokens/range-token.ts:5](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/tokens/range-token.ts#L5)

## Extends

- [`Token`](../wiki/Class.Token)

## Properties

### begin

> **begin**: `number`

Defined in: [tokens/range-token.ts:8](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/tokens/range-token.ts#L8)

#### Inherited from

[`Token`](../wiki/Class.Token).[`begin`](../wiki/Class.Token#begin)

***

### end

> **end**: `number`

Defined in: [tokens/range-token.ts:9](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/tokens/range-token.ts#L9)

#### Inherited from

[`Token`](../wiki/Class.Token).[`end`](../wiki/Class.Token#end)

***

### file?

> `optional` **file?**: `string`

Defined in: [tokens/range-token.ts:12](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/tokens/range-token.ts#L12)

#### Inherited from

[`Token`](../wiki/Class.Token).[`file`](../wiki/Class.Token#file)

***

### input

> **input**: `string`

Defined in: [tokens/range-token.ts:7](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/tokens/range-token.ts#L7)

#### Inherited from

[`Token`](../wiki/Class.Token).[`input`](../wiki/Class.Token#input)

***

### kind

> **kind**: [`TokenKind`](../wiki/Enumeration.TokenKind)

Defined in: [tokens/token.ts:5](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/tokens/token.ts#L5)

#### Inherited from

[`Token`](../wiki/Class.Token).[`kind`](../wiki/Class.Token#kind)

***

### lhs

> **lhs**: [`ValueToken`](../wiki/TypeAlias.ValueToken)

Defined in: [tokens/range-token.ts:10](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/tokens/range-token.ts#L10)

***

### rhs

> **rhs**: [`ValueToken`](../wiki/TypeAlias.ValueToken)

Defined in: [tokens/range-token.ts:11](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/tokens/range-token.ts#L11)

## Methods

### getPosition()

> **getPosition**(): `number`[]

Defined in: [tokens/token.ts:14](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/tokens/token.ts#L14)

#### Returns

`number`[]

#### Inherited from

[`Token`](../wiki/Class.Token).[`getPosition`](../wiki/Class.Token#getposition)

***

### getText()

> **getText**(): `string`

Defined in: [tokens/token.ts:11](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/tokens/token.ts#L11)

#### Returns

`string`

#### Inherited from

[`Token`](../wiki/Class.Token).[`getText`](../wiki/Class.Token#gettext)

***

### size()

> **size**(): `number`

Defined in: [tokens/token.ts:24](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/tokens/token.ts#L24)

#### Returns

`number`

#### Inherited from

[`Token`](../wiki/Class.Token).[`size`](../wiki/Class.Token#size)
