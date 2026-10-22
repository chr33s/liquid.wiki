[@chr33s/liquid](../wiki/globals) / ComparableResult

# Type Alias: ComparableResult

> **ComparableResult** = `boolean` \| `Promise`\<`boolean`\> \| `Generator`\<`unknown`, `boolean`, `any`\>

Defined in: [drop/comparable.ts:7](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/drop/comparable.ts#L7)

Comparison methods may return a boolean, a promise, or a generator.
Operators yield the result, so async `valueOf()` can be awaited.
