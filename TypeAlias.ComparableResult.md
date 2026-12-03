[@chr33s/liquid](../wiki/globals) / ComparableResult

# Type Alias: ComparableResult

> **ComparableResult** = `boolean` \| `Promise`\<`boolean`\> \| `Generator`\<`unknown`, `boolean`, `any`\>

Defined in: [drop/comparable.ts:7](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/drop/comparable.ts#L7)

Comparison methods may return a boolean, a promise, or a generator.
Operators yield the result, so async `valueOf()` can be awaited.
