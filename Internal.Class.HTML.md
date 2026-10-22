[@chr33s/liquid](../wiki/globals) / [Internal](../wiki/Internal) / HTML

# Class: HTML

Defined in: [template/html.ts:6](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/template/html.ts#L6)

## Extends

- [`TemplateImpl`](../wiki/Internal.Class.TemplateImpl)\<[`HTMLToken`](../wiki/Internal.Class.HTMLToken)\>

## Implements

- [`Template`](../wiki/Interface.Template)

## Constructors

### Constructor

> **new HTML**(`token`): `HTML`

Defined in: [template/html.ts:8](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/template/html.ts#L8)

#### Parameters

##### token

[`HTMLToken`](../wiki/Internal.Class.HTMLToken)

#### Returns

`HTML`

#### Overrides

[`TemplateImpl`](../wiki/Internal.Class.TemplateImpl).[`constructor`](../wiki/Internal.Class.TemplateImpl#constructor)

## Properties

### token

> **token**: [`HTMLToken`](../wiki/Internal.Class.HTMLToken)

Defined in: [template/template-impl.ts:2](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/template/template-impl.ts#L2)

#### Implementation of

[`Template`](../wiki/Interface.Template).[`token`](../wiki/Interface.Template#token)

#### Inherited from

[`TemplateImpl`](../wiki/Internal.Class.TemplateImpl).[`token`](../wiki/Internal.Class.TemplateImpl#token)

## Methods

### render()

> **render**(`ctx`, `emitter`): `IterableIterator`\<`void` \| `Promise`\<`void`\>\>

Defined in: [template/html.ts:12](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/template/html.ts#L12)

#### Parameters

##### ctx

[`Context`](../wiki/Class.Context)

##### emitter

[`Emitter`](../wiki/Interface.Emitter)

#### Returns

`IterableIterator`\<`void` \| `Promise`\<`void`\>\>

#### Implementation of

[`Template`](../wiki/Interface.Template).[`render`](../wiki/Interface.Template#render)
