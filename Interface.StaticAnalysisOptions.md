[@chr33s/liquid](../wiki/globals) / StaticAnalysisOptions

# Interface: StaticAnalysisOptions

Defined in: [template/analysis.ts:120](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/template/analysis.ts#L120)

## Extends

- [`OperationOptions`](../wiki/Interface.OperationOptions)

## Properties

### partials?

> `optional` **partials?**: `boolean`

Defined in: [template/analysis.ts:124](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/template/analysis.ts#L124)

When `true` (the default), try to load partial templates and analyze them too.

***

### signal?

> `optional` **signal?**: `AbortSignal`

Defined in: [util/operation.ts:2](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/util/operation.ts#L2)

#### Inherited from

[`OperationOptions`](../wiki/Interface.OperationOptions).[`signal`](../wiki/Interface.OperationOptions#signal)
