[@chr33s/liquid](../wiki/globals) / [Internal](../wiki/Internal) / Cache

# Interface: Cache\<T\>

Defined in: [cache/cache.ts:3](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/cache/cache.ts#L3)

## Type Parameters

### T

`T`

## Methods

### read()

> **read**(`key`): `T` \| `Promise`\<`T` \| `undefined`\> \| `undefined`

Defined in: [cache/cache.ts:5](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/cache/cache.ts#L5)

#### Parameters

##### key

`string`

#### Returns

`T` \| `Promise`\<`T` \| `undefined`\> \| `undefined`

***

### remove()

> **remove**(`key`): `void` \| `Promise`\<`void`\>

Defined in: [cache/cache.ts:6](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/cache/cache.ts#L6)

#### Parameters

##### key

`string`

#### Returns

`void` \| `Promise`\<`void`\>

***

### write()

> **write**(`key`, `value`): `void` \| `Promise`\<`void`\>

Defined in: [cache/cache.ts:4](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/cache/cache.ts#L4)

#### Parameters

##### key

`string`

##### value

`T`

#### Returns

`void` \| `Promise`\<`void`\>
