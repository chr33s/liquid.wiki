[@chr33s/liquid](../wiki/globals) / LiquidLimitError

# Class: LiquidLimitError

Defined in: [util/error.ts:93](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/util/error.ts#L93)

## Extends

- `Error`

## Constructors

### Constructor

> **new LiquidLimitError**(`message`): `LiquidLimitError`

Defined in: [util/error.ts:95](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/util/error.ts#L95)

#### Parameters

##### message

`string`

#### Returns

`LiquidLimitError`

#### Overrides

`Error.constructor`

## Properties

### code

> `readonly` **code**: `"LIMIT_EXCEEDED"` = `'LIMIT_EXCEEDED'`

Defined in: [util/error.ts:94](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/util/error.ts#L94)

## Methods

### is()

> `static` **is**(`obj`): `obj is LiquidLimitError`

Defined in: [util/error.ts:99](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/util/error.ts#L99)

#### Parameters

##### obj

`unknown`

#### Returns

`obj is LiquidLimitError`
