[@chr33s/liquid](../wiki/globals) / [Internal](../wiki/Internal) / TagClass

# Interface: TagClass

Defined in: [template/tag.ts:25](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/template/tag.ts#L25)

## Constructors

### Constructor

> **new TagClass**(`token`, `tokens`, `liquid`, `parser`): [`Tag`](../wiki/Class.Tag)

Defined in: [template/tag.ts:29](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/template/tag.ts#L29)

`parser` is the parser for this template. [Tag](../wiki/Class.Tag) does not store it; subclasses that need it take this fourth argument.

#### Parameters

##### token

[`TagToken`](../wiki/Class.TagToken)

##### tokens

[`TopLevelToken`](../wiki/TypeAlias.TopLevelToken)[]

##### liquid

[`Liquid`](../wiki/Class.Liquid)

##### parser

[`Parser`](../wiki/Class.Parser)

#### Returns

[`Tag`](../wiki/Class.Tag)
