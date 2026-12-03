[@chr33s/liquid](../wiki/globals) / BlockTag

# Class: BlockTag

Defined in: [tags/block.ts:8](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/tags/block.ts#L8)

## Extends

- [`Tag`](../wiki/Class.Tag)

## Constructors

### Constructor

> **new BlockTag**(`token`, `remainTokens`, `liquid`, `parser`): `default`

Defined in: [tags/block.ts:12](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/tags/block.ts#L12)

#### Parameters

##### token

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

### block

> **block**: `string`

Defined in: [tags/block.ts:9](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/tags/block.ts#L9)

***

### liquid

> **liquid**: [`Liquid`](../wiki/Class.Liquid)

Defined in: [template/tag.ts:13](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/template/tag.ts#L13)

#### Inherited from

[`Tag`](../wiki/Class.Tag).[`liquid`](../wiki/Class.Tag#liquid)

***

### name

> **name**: `string`

Defined in: [template/tag.ts:12](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/template/tag.ts#L12)

#### Inherited from

[`Tag`](../wiki/Class.Tag).[`name`](../wiki/Class.Tag#name)

***

### templates

> **templates**: [`Template`](../wiki/Interface.Template)[] = `[]`

Defined in: [tags/block.ts:10](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/tags/block.ts#L10)

***

### token

> **token**: [`TagToken`](../wiki/Class.TagToken)

Defined in: [template/template-impl.ts:2](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/template/template-impl.ts#L2)

#### Inherited from

[`Tag`](../wiki/Class.Tag).[`token`](../wiki/Class.Tag#token)

***

### tokenizer

> `protected` **tokenizer**: [`Tokenizer`](../wiki/Class.Tokenizer)

Defined in: [template/tag.ts:14](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/template/tag.ts#L14)

#### Inherited from

[`Tag`](../wiki/Class.Tag).[`tokenizer`](../wiki/Class.Tag#tokenizer)

## Methods

### blockScope()

> **blockScope**(): `Iterable`\<`string`\>

Defined in: [tags/block.ts:66](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/tags/block.ts#L66)

#### Returns

`Iterable`\<`string`\>

***

### children()

> **children**(): `Generator`\<`unknown`, [`Template`](../wiki/Interface.Template)[]\>

Defined in: [tags/block.ts:62](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/tags/block.ts#L62)

#### Returns

`Generator`\<`unknown`, [`Template`](../wiki/Interface.Template)[]\>

***

### render()

> **render**(`ctx`, `emitter`): `Generator`\<`unknown`, `unknown`, `unknown`\>

Defined in: [tags/block.ts:25](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/tags/block.ts#L25)

#### Parameters

##### ctx

[`Context`](../wiki/Class.Context)

##### emitter

[`Emitter`](../wiki/Interface.Emitter)

#### Returns

`Generator`\<`unknown`, `unknown`, `unknown`\>

#### Overrides

[`Tag`](../wiki/Class.Tag).[`render`](../wiki/Class.Tag#render)
