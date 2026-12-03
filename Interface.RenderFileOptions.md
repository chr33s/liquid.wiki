[@chr33s/liquid](../wiki/globals) / RenderFileOptions

# Interface: RenderFileOptions

Defined in: [liquid-options.ts:126](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L126)

## Extends

- [`RenderOptions`](../wiki/Interface.RenderOptions)

## Properties

### globals?

> `optional` **globals?**: `object`

Defined in: [liquid-options.ts:111](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L111)

Same as `globals` on LiquidOptions, but only for current render() call

#### Inherited from

[`RenderOptions`](../wiki/Interface.RenderOptions).[`globals`](../wiki/Interface.RenderOptions#globals)

***

### lookupType?

> `optional` **lookupType?**: [`LookupType`](../wiki/Enumeration.LookupType)

Defined in: [liquid-options.ts:127](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L127)

***

### outputLengthLimit?

> `optional` **outputLengthLimit?**: `number`

Defined in: [liquid-options.ts:123](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L123)

For DoS handling, limit total output length in one `render()` call.

#### Inherited from

[`RenderOptions`](../wiki/Interface.RenderOptions).[`outputLengthLimit`](../wiki/Interface.RenderOptions#outputlengthlimit)

***

### ownPropertyOnly?

> `optional` **ownPropertyOnly?**: `boolean`

Defined in: [liquid-options.ts:119](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L119)

Same as `ownPropertyOnly` on LiquidOptions, but only for current render() call

#### Inherited from

[`RenderOptions`](../wiki/Interface.RenderOptions).[`ownPropertyOnly`](../wiki/Interface.RenderOptions#ownpropertyonly)

***

### signal?

> `optional` **signal?**: `AbortSignal`

Defined in: [util/operation.ts:2](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/util/operation.ts#L2)

#### Inherited from

[`RenderOptions`](../wiki/Interface.RenderOptions).[`signal`](../wiki/Interface.RenderOptions#signal)

***

### strictVariables?

> `optional` **strictVariables?**: `boolean`

Defined in: [liquid-options.ts:115](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L115)

Same as `strictVariables` on LiquidOptions, but only for current render() call

#### Inherited from

[`RenderOptions`](../wiki/Interface.RenderOptions).[`strictVariables`](../wiki/Interface.RenderOptions#strictvariables)

***

### templateLimit?

> `optional` **templateLimit?**: `number`

Defined in: [liquid-options.ts:121](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L121)

For DoS handling, limit total renders of tag/HTML/output in one `render()` call.

#### Inherited from

[`RenderOptions`](../wiki/Interface.RenderOptions).[`templateLimit`](../wiki/Interface.RenderOptions#templatelimit)
