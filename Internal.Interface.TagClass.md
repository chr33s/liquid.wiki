[@chr33s/liquid](../wiki/globals) / [Internal](../wiki/Internal) / TagClass

# Interface: TagClass

Defined in: [template/tag.ts:25](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/template/tag.ts#L25)

## Constructors

### Constructor

> **new TagClass**(`token`, `tokens`, `liquid`, `parser`): [`Tag`](../wiki/Class.Tag)

Defined in: [template/tag.ts:29](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/template/tag.ts#L29)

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
