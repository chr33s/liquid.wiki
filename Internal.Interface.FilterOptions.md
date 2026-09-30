[@chr33s/liquid](../wiki/globals) / [Internal](../wiki/Internal) / FilterOptions

# Interface: FilterOptions

Defined in: [template/filter-impl-options.ts:13](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/template/filter-impl-options.ts#L13)

## Properties

### handler

> **handler**: [`FilterHandler`](../wiki/Internal.TypeAlias.FilterHandler)

Defined in: [template/filter-impl-options.ts:14](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/template/filter-impl-options.ts#L14)

***

### lenient?

> `optional` **lenient?**: `boolean`

Defined in: [template/filter-impl-options.ts:17](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/template/filter-impl-options.ts#L17)

When `lenientIf` is set, undefined variables passed to this filter evaluate to null instead of throwing.

***

### raw

> **raw**: `boolean`

Defined in: [template/filter-impl-options.ts:15](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/template/filter-impl-options.ts#L15)
