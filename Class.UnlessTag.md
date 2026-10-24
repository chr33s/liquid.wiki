[@chr33s/liquid](../wiki/globals) / UnlessTag

# Class: UnlessTag

Defined in: [tags/unless.ts:8](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/tags/unless.ts#L8)

## Extends

- [`Tag`](../wiki/Class.Tag)

## Constructors

### Constructor

> **new UnlessTag**(`tagToken`, `remainTokens`, `liquid`, `parser`): `default`

Defined in: [tags/unless.ts:12](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/tags/unless.ts#L12)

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

### branches

> **branches**: `object`[] = `[]`

Defined in: [tags/unless.ts:9](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/tags/unless.ts#L9)

#### templates

> **templates**: [`Template`](../wiki/Interface.Template)[]

#### test

> **test**: (`val`, `ctx`) => `boolean`

##### Parameters

###### val

`any`

###### ctx

[`Context`](../wiki/Class.Context)

##### Returns

`boolean`

#### value

> **value**: [`Value`](../wiki/Class.Value)

***

### elseTemplates

> **elseTemplates**: [`Template`](../wiki/Interface.Template)[] = `[]`

Defined in: [tags/unless.ts:10](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/tags/unless.ts#L10)

***

### liquid

> **liquid**: [`Liquid`](../wiki/Class.Liquid)

Defined in: [template/tag.ts:13](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/template/tag.ts#L13)

#### Inherited from

[`Tag`](../wiki/Class.Tag).[`liquid`](../wiki/Class.Tag#liquid)

***

### name

> **name**: `string`

Defined in: [template/tag.ts:12](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/template/tag.ts#L12)

#### Inherited from

[`Tag`](../wiki/Class.Tag).[`name`](../wiki/Class.Tag#name)

***

### token

> **token**: [`TagToken`](../wiki/Class.TagToken)

Defined in: [template/template-impl.ts:2](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/template/template-impl.ts#L2)

#### Inherited from

[`Tag`](../wiki/Class.Tag).[`token`](../wiki/Class.Tag#token)

***

### tokenizer

> `protected` **tokenizer**: [`Tokenizer`](../wiki/Class.Tokenizer)

Defined in: [template/tag.ts:14](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/template/tag.ts#L14)

#### Inherited from

[`Tag`](../wiki/Class.Tag).[`tokenizer`](../wiki/Class.Tag#tokenizer)

## Methods

### arguments()

> **arguments**(): [`Arguments`](../wiki/TypeAlias.Arguments)

Defined in: [tags/unless.ts:67](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/tags/unless.ts#L67)

#### Returns

[`Arguments`](../wiki/TypeAlias.Arguments)

***

### children()

> **children**(): `Generator`\<`unknown`, [`Template`](../wiki/Interface.Template)[]\>

Defined in: [tags/unless.ts:61](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/tags/unless.ts#L61)

#### Returns

`Generator`\<`unknown`, [`Template`](../wiki/Interface.Template)[]\>

***

### render()

> **render**(`ctx`, `emitter`): `Generator`\<`unknown`, `unknown`, `unknown`\>

Defined in: [tags/unless.ts:48](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/tags/unless.ts#L48)

#### Parameters

##### ctx

[`Context`](../wiki/Class.Context)

##### emitter

[`Emitter`](../wiki/Interface.Emitter)

#### Returns

`Generator`\<`unknown`, `unknown`, `unknown`\>

#### Overrides

[`Tag`](../wiki/Class.Tag).[`render`](../wiki/Class.Tag#render)
