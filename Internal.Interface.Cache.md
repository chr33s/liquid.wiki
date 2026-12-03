[@chr33s/liquid](../wiki/globals) / [Internal](../wiki/Internal) / Cache

# Interface: Cache\<T\>

Defined in: [cache/cache.ts:3](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/cache/cache.ts#L3)

## Type Parameters

### T

`T`

## Methods

### read()

> **read**(`key`): `T` \| `Promise`\<`T` \| `undefined`\> \| `undefined`

Defined in: [cache/cache.ts:5](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/cache/cache.ts#L5)

#### Parameters

##### key

`string`

#### Returns

`T` \| `Promise`\<`T` \| `undefined`\> \| `undefined`

***

### remove()

> **remove**(`key`): `void` \| `Promise`\<`void`\>

Defined in: [cache/cache.ts:6](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/cache/cache.ts#L6)

#### Parameters

##### key

`string`

#### Returns

`void` \| `Promise`\<`void`\>

***

### write()

> **write**(`key`, `value`): `void` \| `Promise`\<`void`\>

Defined in: [cache/cache.ts:4](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/cache/cache.ts#L4)

#### Parameters

##### key

`string`

##### value

`T`

#### Returns

`void` \| `Promise`\<`void`\>
