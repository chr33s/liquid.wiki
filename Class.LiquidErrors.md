[@chr33s/liquid](../wiki/globals) / LiquidErrors

# Class: LiquidErrors

Defined in: [util/error.ts:58](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/util/error.ts#L58)

## Extends

- [`LiquidError`](../wiki/Class.LiquidError)

## Constructors

### Constructor

> **new LiquidErrors**(`errors`): `LiquidErrors`

Defined in: [util/error.ts:60](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/util/error.ts#L60)

#### Parameters

##### errors

[`LiquidError`](../wiki/Class.LiquidError)[]

#### Returns

`LiquidErrors`

#### Overrides

[`LiquidError`](../wiki/Class.LiquidError).[`constructor`](../wiki/Class.LiquidError#constructor)

## Properties

### code

> `readonly` **code**: `"LIQUID_ERRORS"` = `'LIQUID_ERRORS'`

Defined in: [util/error.ts:59](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/util/error.ts#L59)

#### Overrides

[`LiquidError`](../wiki/Class.LiquidError).[`code`](../wiki/Class.LiquidError#code)

***

### context

> **context**: `string` = `''`

Defined in: [util/error.ts:8](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/util/error.ts#L8)

#### Inherited from

[`LiquidError`](../wiki/Class.LiquidError).[`context`](../wiki/Class.LiquidError#context)

***

### errors

> **errors**: [`LiquidError`](../wiki/Class.LiquidError)[]

Defined in: [util/error.ts:60](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/util/error.ts#L60)

***

### originalError?

> `optional` **originalError?**: `Error`

Defined in: [util/error.ts:9](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/util/error.ts#L9)

#### Inherited from

[`LiquidError`](../wiki/Class.LiquidError).[`originalError`](../wiki/Class.LiquidError#originalerror)

***

### token

> **token**: [`Token`](../wiki/Class.Token)

Defined in: [util/error.ts:7](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/util/error.ts#L7)

#### Inherited from

[`LiquidError`](../wiki/Class.LiquidError).[`token`](../wiki/Class.LiquidError#token)

## Methods

### update()

> `protected` **update**(): `void`

Defined in: [util/error.ts:15](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/util/error.ts#L15)

#### Returns

`void`

#### Inherited from

[`LiquidError`](../wiki/Class.LiquidError).[`update`](../wiki/Class.LiquidError#update)

***

### is()

> `static` **is**(`obj`): `obj is LiquidErrors`

Defined in: [util/error.ts:67](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/util/error.ts#L67)

#### Parameters

##### obj

`unknown`

#### Returns

`obj is LiquidErrors`

#### Overrides

[`LiquidError`](../wiki/Class.LiquidError).[`is`](../wiki/Class.LiquidError#is)
