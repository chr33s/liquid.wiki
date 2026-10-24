[@chr33s/liquid](../wiki/globals) / RenderFileOptions

# Interface: RenderFileOptions

Defined in: [liquid-options.ts:120](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/liquid-options.ts#L120)

## Extends

- [`RenderOptions`](../wiki/Interface.RenderOptions)

## Properties

### globals?

> `optional` **globals?**: `object`

Defined in: [liquid-options.ts:105](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/liquid-options.ts#L105)

Same as `globals` on LiquidOptions, but only for current render() call

#### Inherited from

[`RenderOptions`](../wiki/Interface.RenderOptions).[`globals`](../wiki/Interface.RenderOptions#globals)

***

### lookupType?

> `optional` **lookupType?**: [`LookupType`](../wiki/Enumeration.LookupType)

Defined in: [liquid-options.ts:121](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/liquid-options.ts#L121)

***

### outputLengthLimit?

> `optional` **outputLengthLimit?**: `number`

Defined in: [liquid-options.ts:117](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/liquid-options.ts#L117)

For DoS handling, limit total output length in one `render()` call.

#### Inherited from

[`RenderOptions`](../wiki/Interface.RenderOptions).[`outputLengthLimit`](../wiki/Interface.RenderOptions#outputlengthlimit)

***

### ownPropertyOnly?

> `optional` **ownPropertyOnly?**: `boolean`

Defined in: [liquid-options.ts:113](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/liquid-options.ts#L113)

Same as `ownPropertyOnly` on LiquidOptions, but only for current render() call

#### Inherited from

[`RenderOptions`](../wiki/Interface.RenderOptions).[`ownPropertyOnly`](../wiki/Interface.RenderOptions#ownpropertyonly)

***

### signal?

> `optional` **signal?**: `AbortSignal`

Defined in: [util/operation.ts:2](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/util/operation.ts#L2)

#### Inherited from

[`RenderOptions`](../wiki/Interface.RenderOptions).[`signal`](../wiki/Interface.RenderOptions#signal)

***

### strictVariables?

> `optional` **strictVariables?**: `boolean`

Defined in: [liquid-options.ts:109](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/liquid-options.ts#L109)

Same as `strictVariables` on LiquidOptions, but only for current render() call

#### Inherited from

[`RenderOptions`](../wiki/Interface.RenderOptions).[`strictVariables`](../wiki/Interface.RenderOptions#strictvariables)

***

### templateLimit?

> `optional` **templateLimit?**: `number`

Defined in: [liquid-options.ts:115](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/liquid-options.ts#L115)

For DoS handling, limit total renders of tag/HTML/output in one `render()` call.

#### Inherited from

[`RenderOptions`](../wiki/Interface.RenderOptions).[`templateLimit`](../wiki/Interface.RenderOptions#templatelimit)
