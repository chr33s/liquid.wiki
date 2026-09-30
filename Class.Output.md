[@chr33s/liquid](../wiki/globals) / Output

# Class: Output

Defined in: [template/output.ts:11](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/template/output.ts#L11)

## Extends

- [`TemplateImpl`](../wiki/Internal.Class.TemplateImpl)\<[`OutputToken`](../wiki/Internal.Class.OutputToken)\>

## Implements

- [`Template`](../wiki/Interface.Template)

## Constructors

### Constructor

> **new Output**(`token`, `liquid`): `Output`

Defined in: [template/output.ts:13](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/template/output.ts#L13)

#### Parameters

##### token

[`OutputToken`](../wiki/Internal.Class.OutputToken)

##### liquid

[`Liquid`](../wiki/Class.Liquid)

#### Returns

`Output`

#### Overrides

[`TemplateImpl`](../wiki/Internal.Class.TemplateImpl).[`constructor`](../wiki/Internal.Class.TemplateImpl#constructor)

## Properties

### token

> **token**: [`OutputToken`](../wiki/Internal.Class.OutputToken)

Defined in: [template/template-impl.ts:2](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/template/template-impl.ts#L2)

#### Implementation of

[`Template`](../wiki/Interface.Template).[`token`](../wiki/Interface.Template#token)

#### Inherited from

[`TemplateImpl`](../wiki/Internal.Class.TemplateImpl).[`token`](../wiki/Internal.Class.TemplateImpl#token)

***

### value

> **value**: [`Value`](../wiki/Class.Value)

Defined in: [template/output.ts:12](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/template/output.ts#L12)

## Methods

### arguments()

> **arguments**(): [`Arguments`](../wiki/TypeAlias.Arguments)

Defined in: [template/output.ts:29](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/template/output.ts#L29)

#### Returns

[`Arguments`](../wiki/TypeAlias.Arguments)

#### Implementation of

[`Template`](../wiki/Interface.Template).[`arguments`](../wiki/Interface.Template#arguments)

***

### render()

> **render**(`ctx`, `emitter`): `IterableIterator`\<`unknown`\>

Defined in: [template/output.ts:24](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/template/output.ts#L24)

#### Parameters

##### ctx

[`Context`](../wiki/Class.Context)

##### emitter

[`Emitter`](../wiki/Interface.Emitter)

#### Returns

`IterableIterator`\<`unknown`\>

#### Implementation of

[`Template`](../wiki/Interface.Template).[`render`](../wiki/Interface.Template#render)
