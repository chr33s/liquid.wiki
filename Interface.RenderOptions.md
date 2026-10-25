[@chr33s/liquid](../wiki/globals) / RenderOptions

# Interface: RenderOptions

Defined in: [liquid-options.ts:101](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid-options.ts#L101)

## Extends

- [`OperationOptions`](../wiki/Interface.OperationOptions)

## Extended by

- [`RenderFileOptions`](../wiki/Interface.RenderFileOptions)

## Properties

### globals?

> `optional` **globals?**: `object`

Defined in: [liquid-options.ts:105](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid-options.ts#L105)

Same as `globals` on LiquidOptions, but only for current render() call

***

### outputLengthLimit?

> `optional` **outputLengthLimit?**: `number`

Defined in: [liquid-options.ts:117](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid-options.ts#L117)

For DoS handling, limit total output length in one `render()` call.

***

### ownPropertyOnly?

> `optional` **ownPropertyOnly?**: `boolean`

Defined in: [liquid-options.ts:113](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid-options.ts#L113)

Same as `ownPropertyOnly` on LiquidOptions, but only for current render() call

***

### signal?

> `optional` **signal?**: `AbortSignal`

Defined in: [util/operation.ts:2](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/util/operation.ts#L2)

#### Inherited from

[`OperationOptions`](../wiki/Interface.OperationOptions).[`signal`](../wiki/Interface.OperationOptions#signal)

***

### strictVariables?

> `optional` **strictVariables?**: `boolean`

Defined in: [liquid-options.ts:109](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid-options.ts#L109)

Same as `strictVariables` on LiquidOptions, but only for current render() call

***

### templateLimit?

> `optional` **templateLimit?**: `number`

Defined in: [liquid-options.ts:115](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid-options.ts#L115)

For DoS handling, limit total renders of tag/HTML/output in one `render()` call.
