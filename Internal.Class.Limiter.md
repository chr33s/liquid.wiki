[@chr33s/liquid](../wiki/globals) / [Internal](../wiki/Internal) / Limiter

# Class: Limiter

Defined in: [util/limiter.ts:3](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/util/limiter.ts#L3)

## Constructors

### Constructor

> **new Limiter**(`resource`, `limit`): `Limiter`

Defined in: [util/limiter.ts:7](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/util/limiter.ts#L7)

#### Parameters

##### resource

`string`

##### limit

`number`

#### Returns

`Limiter`

## Accessors

### remaining

#### Get Signature

> **get** **remaining**(): `number`

Defined in: [util/limiter.ts:11](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/util/limiter.ts#L11)

##### Returns

`number`

## Methods

### check()

> **check**(`count`): `void`

Defined in: [util/limiter.ts:25](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/util/limiter.ts#L25)

#### Parameters

##### count

`number`

#### Returns

`void`

***

### release()

> **release**(`count`): `void`

Defined in: [util/limiter.ts:20](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/util/limiter.ts#L20)

#### Parameters

##### count

`number`

#### Returns

`void`

***

### use()

> **use**(`count`): `void`

Defined in: [util/limiter.ts:14](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/util/limiter.ts#L14)

#### Parameters

##### count

`number`

#### Returns

`void`
