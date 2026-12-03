[@chr33s/liquid](../wiki/globals) / DecrementTag

# Class: DecrementTag

Defined in: [tags/decrement.ts:5](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/tags/decrement.ts#L5)

## Extends

- [`Tag`](../wiki/Class.Tag)

## Constructors

### Constructor

> **new DecrementTag**(`token`, `remainTokens`, `liquid`): `default`

Defined in: [tags/decrement.ts:8](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/tags/decrement.ts#L8)

#### Parameters

##### token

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

### localScope()

> **localScope**(): `Iterable`\<`string` \| [`IdentifierToken`](../wiki/Internal.Class.IdentifierToken)\>

Defined in: [tags/decrement.ts:22](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/tags/decrement.ts#L22)

#### Returns

`Iterable`\<`string` \| [`IdentifierToken`](../wiki/Internal.Class.IdentifierToken)\>

***

### render()

> **render**(`context`, `emitter`): `Generator`\<`void` \| `Promise`\<`void`\>, `void`, `unknown`\>

Defined in: [tags/decrement.ts:14](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/tags/decrement.ts#L14)

#### Parameters

##### context

[`Context`](../wiki/Class.Context)

##### emitter

[`Emitter`](../wiki/Interface.Emitter)

#### Returns

`Generator`\<`void` \| `Promise`\<`void`\>, `void`, `unknown`\>

#### Overrides

[`Tag`](../wiki/Class.Tag).[`render`](../wiki/Class.Tag#render)
