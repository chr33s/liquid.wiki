[@chr33s/liquid](../wiki/globals) / RenderOptions

# Interface: RenderOptions

Defined in: [liquid-options.ts:107](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L107)

## Extends

- [`OperationOptions`](../wiki/Interface.OperationOptions)

## Extended by

- [`RenderFileOptions`](../wiki/Interface.RenderFileOptions)

## Properties

### globals?

> `optional` **globals?**: `object`

Defined in: [liquid-options.ts:111](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L111)

Same as `globals` on LiquidOptions, but only for current render() call

***

### outputLengthLimit?

> `optional` **outputLengthLimit?**: `number`

Defined in: [liquid-options.ts:123](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L123)

For DoS handling, limit total output length in one `render()` call.

***

### ownPropertyOnly?

> `optional` **ownPropertyOnly?**: `boolean`

Defined in: [liquid-options.ts:119](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L119)

Same as `ownPropertyOnly` on LiquidOptions, but only for current render() call

***

### signal?

> `optional` **signal?**: `AbortSignal`

Defined in: [util/operation.ts:2](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/util/operation.ts#L2)

#### Inherited from

[`OperationOptions`](../wiki/Interface.OperationOptions).[`signal`](../wiki/Interface.OperationOptions#signal)

***

### strictVariables?

> `optional` **strictVariables?**: `boolean`

Defined in: [liquid-options.ts:115](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L115)

Same as `strictVariables` on LiquidOptions, but only for current render() call

***

### templateLimit?

> `optional` **templateLimit?**: `number`

Defined in: [liquid-options.ts:121](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L121)

For DoS handling, limit total renders of tag/HTML/output in one `render()` call.
