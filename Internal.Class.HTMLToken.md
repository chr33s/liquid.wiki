[@chr33s/liquid](../wiki/globals) / [Internal](../wiki/Internal) / HTMLToken

# Class: HTMLToken

Defined in: [tokens/html-token.ts:4](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/tokens/html-token.ts#L4)

## Extends

- [`Token`](../wiki/Class.Token)

## Constructors

### Constructor

> **new HTMLToken**(`input`, `begin`, `end`, `file?`): `HTMLToken`

Defined in: [tokens/html-token.ts:7](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/tokens/html-token.ts#L7)

#### Parameters

##### input

`string`

##### begin

`number`

##### end

`number`

##### file?

`string`

#### Returns

`HTMLToken`

#### Overrides

[`Token`](../wiki/Class.Token).[`constructor`](../wiki/Class.Token#constructor)

## Properties

### begin

> **begin**: `number`

Defined in: [tokens/html-token.ts:9](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/tokens/html-token.ts#L9)

#### Inherited from

[`Token`](../wiki/Class.Token).[`begin`](../wiki/Class.Token#begin)

***

### end

> **end**: `number`

Defined in: [tokens/html-token.ts:10](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/tokens/html-token.ts#L10)

#### Inherited from

[`Token`](../wiki/Class.Token).[`end`](../wiki/Class.Token#end)

***

### file?

> `optional` **file?**: `string`

Defined in: [tokens/html-token.ts:11](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/tokens/html-token.ts#L11)

#### Inherited from

[`Token`](../wiki/Class.Token).[`file`](../wiki/Class.Token#file)

***

### input

> **input**: `string`

Defined in: [tokens/html-token.ts:8](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/tokens/html-token.ts#L8)

#### Inherited from

[`Token`](../wiki/Class.Token).[`input`](../wiki/Class.Token#input)

***

### kind

> **kind**: [`TokenKind`](../wiki/Enumeration.TokenKind)

Defined in: [tokens/token.ts:5](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/tokens/token.ts#L5)

#### Inherited from

[`Token`](../wiki/Class.Token).[`kind`](../wiki/Class.Token#kind)

***

### trimLeft

> **trimLeft**: `number` = `0`

Defined in: [tokens/html-token.ts:5](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/tokens/html-token.ts#L5)

***

### trimRight

> **trimRight**: `number` = `0`

Defined in: [tokens/html-token.ts:6](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/tokens/html-token.ts#L6)

## Methods

### getContent()

> **getContent**(): `string`

Defined in: [tokens/html-token.ts:15](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/tokens/html-token.ts#L15)

#### Returns

`string`

***

### getPosition()

> **getPosition**(): `number`[]

Defined in: [tokens/token.ts:14](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/tokens/token.ts#L14)

#### Returns

`number`[]

#### Inherited from

[`Token`](../wiki/Class.Token).[`getPosition`](../wiki/Class.Token#getposition)

***

### getText()

> **getText**(): `string`

Defined in: [tokens/token.ts:11](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/tokens/token.ts#L11)

#### Returns

`string`

#### Inherited from

[`Token`](../wiki/Class.Token).[`getText`](../wiki/Class.Token#gettext)

***

### size()

> **size**(): `number`

Defined in: [tokens/token.ts:24](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/tokens/token.ts#L24)

#### Returns

`number`

#### Inherited from

[`Token`](../wiki/Class.Token).[`size`](../wiki/Class.Token#size)
