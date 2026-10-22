[@chr33s/liquid](../wiki/globals) / ComparableResult

# Type Alias: ComparableResult

> **ComparableResult** = `boolean` \| `Promise`\<`boolean`\> \| `Generator`\<`unknown`, `boolean`, `any`\>

Defined in: [drop/comparable.ts:7](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/drop/comparable.ts#L7)

Comparison methods may return a boolean, a promise, or a generator.
Operators yield the result, so async `valueOf()` can be awaited.
