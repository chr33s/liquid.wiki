[@chr33s/liquid](../wiki/globals) / [Internal](../wiki/Internal) / Operation

# Class: Operation

Defined in: [util/operation.ts:18](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/util/operation.ts#L18)

## Constructors

### Constructor

> **new Operation**(...`signals`): `Operation`

Defined in: [util/operation.ts:29](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/util/operation.ts#L29)

#### Parameters

##### signals

...(`AbortSignal` \| `undefined`)[]

#### Returns

`Operation`

## Properties

### controller

> `readonly` **controller**: `AbortController`

Defined in: [util/operation.ts:19](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/util/operation.ts#L19)

***

### signal

> `readonly` **signal**: `AbortSignal`

Defined in: [util/operation.ts:20](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/util/operation.ts#L20)

## Methods

### abort()

> **abort**(`reason?`): `void`

Defined in: [util/operation.ts:46](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/util/operation.ts#L46)

#### Parameters

##### reason?

`unknown`

#### Returns

`void`

***

### check()

> **check**(): `void`

Defined in: [util/operation.ts:53](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/util/operation.ts#L53)

#### Returns

`void`

***

### checkpoint()

> **checkpoint**(): `Promise`\<`void`\> \| `undefined`

Defined in: [util/operation.ts:58](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/util/operation.ts#L58)

#### Returns

`Promise`\<`void`\> \| `undefined`

***

### covers()

> **covers**(`signal?`): `boolean`

Defined in: [util/operation.ts:42](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/util/operation.ts#L42)

#### Parameters

##### signal?

`AbortSignal`

#### Returns

`boolean`

***

### drain()

> **drain**(): `Promise`\<`void`\>

Defined in: [util/operation.ts:110](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/util/operation.ts#L110)

#### Returns

`Promise`\<`void`\>

***

### finish()

> **finish**(): `void`

Defined in: [util/operation.ts:114](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/util/operation.ts#L114)

#### Returns

`void`

***

### join()

> **join**\<`T`\>(`task`): `Promise`\<`T`\>

Defined in: [util/operation.ts:101](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/util/operation.ts#L101)

#### Type Parameters

##### T

`T`

#### Parameters

##### task

`Promise`\<`T`\>

#### Returns

`Promise`\<`T`\>

***

### wait()

> **wait**\<`T`\>(`value`): `Promise`\<`T`\>

Defined in: [util/operation.ts:69](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/util/operation.ts#L69)

#### Type Parameters

##### T

`T`

#### Parameters

##### value

`PromiseLike`\<`T`\>

#### Returns

`Promise`\<`T`\>
