[@chr33s/liquid](../wiki/globals) / ComparableResult

# Type Alias: ComparableResult

> **ComparableResult** = `boolean` \| `Promise`\<`boolean`\> \| `Generator`\<`unknown`, `boolean`, `any`\>

Defined in: [drop/comparable.ts:7](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/drop/comparable.ts#L7)

Comparison methods may return a boolean, a promise, or a generator.
Operators yield the result, so async `valueOf()` can be awaited.
