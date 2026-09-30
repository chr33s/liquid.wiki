[@chr33s/liquid](../wiki/globals) / CaptureTag

# Class: CaptureTag

Defined in: [tags/capture.ts:8](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tags/capture.ts#L8)

## Extends

- [`Tag`](../wiki/Class.Tag)

## Constructors

### Constructor

> **new CaptureTag**(`tagToken`, `remainTokens`, `liquid`, `parser`): `default`

Defined in: [tags/capture.ts:13](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tags/capture.ts#L13)

#### Parameters

##### tagToken

[`TagToken`](../wiki/Class.TagToken)

##### remainTokens

[`TopLevelToken`](../wiki/TypeAlias.TopLevelToken)[]

##### liquid

[`Liquid`](../wiki/Class.Liquid)

##### parser

[`Parser`](../wiki/Class.Parser)

#### Returns

`default`

#### Overrides

[`Tag`](../wiki/Class.Tag).[`constructor`](../wiki/Class.Tag#constructor)

## Properties

### identifier

> **identifier**: [`IdentifierToken`](../wiki/Internal.Class.IdentifierToken) \| [`QuotedToken`](../wiki/Interface.QuotedToken)

Defined in: [tags/capture.ts:9](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tags/capture.ts#L9)

***

### liquid

> **liquid**: [`Liquid`](../wiki/Class.Liquid)

Defined in: [template/tag.ts:13](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/template/tag.ts#L13)

#### Inherited from

[`Tag`](../wiki/Class.Tag).[`liquid`](../wiki/Class.Tag#liquid)

***

### name

> **name**: `string`

Defined in: [template/tag.ts:12](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/template/tag.ts#L12)

#### Inherited from

[`Tag`](../wiki/Class.Tag).[`name`](../wiki/Class.Tag#name)

***

### templates

> **templates**: [`Template`](../wiki/Interface.Template)[] = `[]`

Defined in: [tags/capture.ts:11](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tags/capture.ts#L11)

***

### token

> **token**: [`TagToken`](../wiki/Class.TagToken)

Defined in: [template/template-impl.ts:2](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/template/template-impl.ts#L2)

#### Inherited from

[`Tag`](../wiki/Class.Tag).[`token`](../wiki/Class.Tag#token)

***

### tokenizer

> `protected` **tokenizer**: [`Tokenizer`](../wiki/Class.Tokenizer)

Defined in: [template/tag.ts:14](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/template/tag.ts#L14)

#### Inherited from

[`Tag`](../wiki/Class.Tag).[`tokenizer`](../wiki/Class.Tag#tokenizer)

***

### variable

> **variable**: `string`

Defined in: [tags/capture.ts:10](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tags/capture.ts#L10)

## Methods

### children()

> **children**(): `Generator`\<`unknown`, [`Template`](../wiki/Interface.Template)[]\>

Defined in: [tags/capture.ts:41](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tags/capture.ts#L41)

#### Returns

`Generator`\<`unknown`, [`Template`](../wiki/Interface.Template)[]\>

***

### localScope()

> **localScope**(): `Iterable`\<`string` \| [`IdentifierToken`](../wiki/Internal.Class.IdentifierToken) \| [`QuotedToken`](../wiki/Interface.QuotedToken)\>

Defined in: [tags/capture.ts:45](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tags/capture.ts#L45)

#### Returns

`Iterable`\<`string` \| [`IdentifierToken`](../wiki/Internal.Class.IdentifierToken) \| [`QuotedToken`](../wiki/Interface.QuotedToken)\>

***

### render()

> **render**(`ctx`): `Generator`\<`unknown`, `unknown`, `string`\>

Defined in: [tags/capture.ts:34](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tags/capture.ts#L34)

#### Parameters

##### ctx

[`Context`](../wiki/Class.Context)

#### Returns

`Generator`\<`unknown`, `unknown`, `string`\>

#### Overrides

[`Tag`](../wiki/Class.Tag).[`render`](../wiki/Class.Tag#render)
