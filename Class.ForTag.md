[@chr33s/liquid](../wiki/globals) / ForTag

# Class: ForTag

Defined in: [tags/for.ts:12](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tags/for.ts#L12)

## Extends

- [`Tag`](../wiki/Class.Tag)

## Constructors

### Constructor

> **new ForTag**(`token`, `remainTokens`, `liquid`, `parser`): `default`

Defined in: [tags/for.ts:19](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tags/for.ts#L19)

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

### collection

> **collection**: [`ValueToken`](../wiki/TypeAlias.ValueToken)

Defined in: [tags/for.ts:14](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tags/for.ts#L14)

***

### elseTemplates

> **elseTemplates**: [`Template`](../wiki/Interface.Template)[] = `[]`

Defined in: [tags/for.ts:17](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tags/for.ts#L17)

***

### hash

> **hash**: [`Hash`](../wiki/Class.Hash)

Defined in: [tags/for.ts:15](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tags/for.ts#L15)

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

Defined in: [tags/for.ts:16](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tags/for.ts#L16)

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

Defined in: [tags/for.ts:13](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tags/for.ts#L13)

## Methods

### arguments()

> **arguments**(): [`Arguments`](../wiki/TypeAlias.Arguments)

Defined in: [tags/for.ts:91](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tags/for.ts#L91)

#### Returns

[`Arguments`](../wiki/TypeAlias.Arguments)

***

### blockScope()

> **blockScope**(`child?`): `Iterable`\<`string`\>

Defined in: [tags/for.ts:98](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tags/for.ts#L98)

#### Parameters

##### child?

[`Template`](../wiki/Interface.Template)

#### Returns

`Iterable`\<`string`\>

***

### children()

> **children**(): `Generator`\<`unknown`, [`Template`](../wiki/Interface.Template)[]\>

Defined in: [tags/for.ts:87](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tags/for.ts#L87)

#### Returns

`Generator`\<`unknown`, [`Template`](../wiki/Interface.Template)[]\>

***

### render()

> **render**(`ctx`, `emitter`): `Generator`\<`unknown`, `unknown`, `unknown`\>

Defined in: [tags/for.ts:40](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/tags/for.ts#L40)

#### Parameters

##### ctx

[`Context`](../wiki/Class.Context)

##### emitter

[`Emitter`](../wiki/Interface.Emitter)

#### Returns

`Generator`\<`unknown`, `unknown`, `unknown`\>

#### Overrides

[`Tag`](../wiki/Class.Tag).[`render`](../wiki/Class.Tag#render)
