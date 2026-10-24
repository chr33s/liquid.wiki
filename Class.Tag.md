[@chr33s/liquid](../wiki/globals) / Tag

# Abstract Class: Tag

Defined in: [template/tag.ts:11](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/template/tag.ts#L11)

## Extends

- [`TemplateImpl`](../wiki/Internal.Class.TemplateImpl)\<[`TagToken`](../wiki/Class.TagToken)\>

## Extended by

- [`AssignTag`](../wiki/Class.AssignTag)
- [`ForTag`](../wiki/Class.ForTag)
- [`CaptureTag`](../wiki/Class.CaptureTag)
- [`CaseTag`](../wiki/Class.CaseTag)
- [`CommentTag`](../wiki/Class.CommentTag)
- [`IncludeTag`](../wiki/Class.IncludeTag)
- [`RenderTag`](../wiki/Class.RenderTag)
- [`DecrementTag`](../wiki/Class.DecrementTag)
- [`IncrementTag`](../wiki/Class.IncrementTag)
- [`CycleTag`](../wiki/Class.CycleTag)
- [`IfTag`](../wiki/Class.IfTag)
- [`LayoutTag`](../wiki/Class.LayoutTag)
- [`BlockTag`](../wiki/Class.BlockTag)
- [`RawTag`](../wiki/Class.RawTag)
- [`TablerowTag`](../wiki/Class.TablerowTag)
- [`UnlessTag`](../wiki/Class.UnlessTag)
- [`BreakTag`](../wiki/Class.BreakTag)
- [`ContinueTag`](../wiki/Class.ContinueTag)
- [`EchoTag`](../wiki/Class.EchoTag)
- [`LiquidTag`](../wiki/Class.LiquidTag)
- [`InlineCommentTag`](../wiki/Class.InlineCommentTag)

## Implements

- [`Template`](../wiki/Interface.Template)

## Constructors

### Constructor

> **new Tag**(`token`, `remainTokens`, `liquid`): `Tag`

Defined in: [template/tag.ts:16](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/template/tag.ts#L16)

#### Parameters

##### token

[`TagToken`](../wiki/Class.TagToken)

##### remainTokens

[`TopLevelToken`](../wiki/TypeAlias.TopLevelToken)[]

##### liquid

[`Liquid`](../wiki/Class.Liquid)

#### Returns

`Tag`

#### Overrides

[`TemplateImpl`](../wiki/Internal.Class.TemplateImpl).[`constructor`](../wiki/Internal.Class.TemplateImpl#constructor)

## Properties

### liquid

> **liquid**: [`Liquid`](../wiki/Class.Liquid)

Defined in: [template/tag.ts:13](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/template/tag.ts#L13)

***

### name

> **name**: `string`

Defined in: [template/tag.ts:12](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/template/tag.ts#L12)

***

### token

> **token**: [`TagToken`](../wiki/Class.TagToken)

Defined in: [template/template-impl.ts:2](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/template/template-impl.ts#L2)

#### Implementation of

[`Template`](../wiki/Interface.Template).[`token`](../wiki/Interface.Template#token)

#### Inherited from

[`TemplateImpl`](../wiki/Internal.Class.TemplateImpl).[`token`](../wiki/Internal.Class.TemplateImpl#token)

***

### tokenizer

> `protected` **tokenizer**: [`Tokenizer`](../wiki/Class.Tokenizer)

Defined in: [template/tag.ts:14](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/template/tag.ts#L14)

## Methods

### render()

> `abstract` **render**(`ctx`, `emitter`): `unknown`

Defined in: [template/tag.ts:22](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/template/tag.ts#L22)

#### Parameters

##### ctx

[`Context`](../wiki/Class.Context)

##### emitter

[`Emitter`](../wiki/Interface.Emitter)

#### Returns

`unknown`

#### Implementation of

[`Template`](../wiki/Interface.Template).[`render`](../wiki/Interface.Template#render)
