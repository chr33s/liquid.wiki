[@chr33s/liquid](../wiki/globals) / InlineCommentTag

# Class: InlineCommentTag

Defined in: [tags/inline-comment.ts:3](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tags/inline-comment.ts#L3)

## Extends

- [`Tag`](../wiki/Class.Tag)

## Constructors

### Constructor

> **new InlineCommentTag**(`tagToken`, `remainTokens`, `liquid`): `default`

Defined in: [tags/inline-comment.ts:4](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tags/inline-comment.ts#L4)

#### Parameters

##### tagToken

[`TagToken`](../wiki/Class.TagToken)

##### remainTokens

[`TopLevelToken`](../wiki/TypeAlias.TopLevelToken)[]

##### liquid

[`Liquid`](../wiki/Class.Liquid)

#### Returns

`default`

#### Overrides

[`Tag`](../wiki/Class.Tag).[`constructor`](../wiki/Class.Tag#constructor)

## Properties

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

## Methods

### render()

> **render**(): `void`

Defined in: [tags/inline-comment.ts:10](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tags/inline-comment.ts#L10)

#### Returns

`void`

#### Overrides

[`Tag`](../wiki/Class.Tag).[`render`](../wiki/Class.Tag#render)
