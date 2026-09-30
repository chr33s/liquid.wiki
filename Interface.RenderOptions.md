[@chr33s/liquid](../wiki/globals) / RenderOptions

# Interface: RenderOptions

Defined in: [liquid-options.ts:99](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/liquid-options.ts#L99)

## Extends

- [`OperationOptions`](../wiki/Interface.OperationOptions)

## Extended by

- [`RenderFileOptions`](../wiki/Interface.RenderFileOptions)

## Properties

### globals?

> `optional` **globals?**: `object`

Defined in: [liquid-options.ts:103](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/liquid-options.ts#L103)

Same as `globals` on LiquidOptions, but only for current render() call

***

### outputLengthLimit?

> `optional` **outputLengthLimit?**: `number`

Defined in: [liquid-options.ts:115](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/liquid-options.ts#L115)

For DoS handling, limit total output length in one `render()` call.

***

### ownPropertyOnly?

> `optional` **ownPropertyOnly?**: `boolean`

Defined in: [liquid-options.ts:111](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/liquid-options.ts#L111)

Same as `ownPropertyOnly` on LiquidOptions, but only for current render() call

***

### signal?

> `optional` **signal?**: `AbortSignal`

Defined in: [util/operation.ts:2](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/util/operation.ts#L2)

#### Inherited from

[`OperationOptions`](../wiki/Interface.OperationOptions).[`signal`](../wiki/Interface.OperationOptions#signal)

***

### strictVariables?

> `optional` **strictVariables?**: `boolean`

Defined in: [liquid-options.ts:107](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/liquid-options.ts#L107)

Same as `strictVariables` on LiquidOptions, but only for current render() call

***

### templateLimit?

> `optional` **templateLimit?**: `number`

Defined in: [liquid-options.ts:113](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/liquid-options.ts#L113)

For DoS handling, limit total renders of tag/HTML/output in one `render()` call.
