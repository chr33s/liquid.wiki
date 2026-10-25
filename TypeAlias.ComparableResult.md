[@chr33s/liquid](../wiki/globals) / ComparableResult

# Type Alias: ComparableResult

> **ComparableResult** = `boolean` \| `Promise`\<`boolean`\> \| `Generator`\<`unknown`, `boolean`, `any`\>

Defined in: [drop/comparable.ts:7](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/drop/comparable.ts#L7)

Comparison methods may return a boolean, a promise, or a generator.
Operators yield the result, so async `valueOf()` can be awaited.
