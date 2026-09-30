[@chr33s/liquid](../wiki/globals) / RenderFileOptions

# Interface: RenderFileOptions

Defined in: [liquid-options.ts:118](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/liquid-options.ts#L118)

## Extends

- [`RenderOptions`](../wiki/Interface.RenderOptions)

## Properties

### globals?

> `optional` **globals?**: `object`

Defined in: [liquid-options.ts:103](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/liquid-options.ts#L103)

Same as `globals` on LiquidOptions, but only for current render() call

#### Inherited from

[`RenderOptions`](../wiki/Interface.RenderOptions).[`globals`](../wiki/Interface.RenderOptions#globals)

***

### lookupType?

> `optional` **lookupType?**: [`LookupType`](../wiki/Enumeration.LookupType)

Defined in: [liquid-options.ts:119](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/liquid-options.ts#L119)

***

### outputLengthLimit?

> `optional` **outputLengthLimit?**: `number`

Defined in: [liquid-options.ts:115](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/liquid-options.ts#L115)

For DoS handling, limit total output length in one `render()` call.

#### Inherited from

[`RenderOptions`](../wiki/Interface.RenderOptions).[`outputLengthLimit`](../wiki/Interface.RenderOptions#outputlengthlimit)

***

### ownPropertyOnly?

> `optional` **ownPropertyOnly?**: `boolean`

Defined in: [liquid-options.ts:111](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/liquid-options.ts#L111)

Same as `ownPropertyOnly` on LiquidOptions, but only for current render() call

#### Inherited from

[`RenderOptions`](../wiki/Interface.RenderOptions).[`ownPropertyOnly`](../wiki/Interface.RenderOptions#ownpropertyonly)

***

### signal?

> `optional` **signal?**: `AbortSignal`

Defined in: [util/operation.ts:2](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/util/operation.ts#L2)

#### Inherited from

[`RenderOptions`](../wiki/Interface.RenderOptions).[`signal`](../wiki/Interface.RenderOptions#signal)

***

### strictVariables?

> `optional` **strictVariables?**: `boolean`

Defined in: [liquid-options.ts:107](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/liquid-options.ts#L107)

Same as `strictVariables` on LiquidOptions, but only for current render() call

#### Inherited from

[`RenderOptions`](../wiki/Interface.RenderOptions).[`strictVariables`](../wiki/Interface.RenderOptions#strictvariables)

***

### templateLimit?

> `optional` **templateLimit?**: `number`

Defined in: [liquid-options.ts:113](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/liquid-options.ts#L113)

For DoS handling, limit total renders of tag/HTML/output in one `render()` call.

#### Inherited from

[`RenderOptions`](../wiki/Interface.RenderOptions).[`templateLimit`](../wiki/Interface.RenderOptions#templatelimit)
