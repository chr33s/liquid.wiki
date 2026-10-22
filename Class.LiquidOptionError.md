[@chr33s/liquid](../wiki/globals) / LiquidOptionError

# Class: LiquidOptionError

Defined in: [util/error.ts:82](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/util/error.ts#L82)

## Extends

- `Error`

## Constructors

### Constructor

> **new LiquidOptionError**(`message`): `LiquidOptionError`

Defined in: [util/error.ts:84](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/util/error.ts#L84)

#### Parameters

##### message

`string`

#### Returns

`LiquidOptionError`

#### Overrides

`Error.constructor`

## Properties

### code

> `readonly` **code**: `"OPTION_ERROR"` = `'OPTION_ERROR'`

Defined in: [util/error.ts:83](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/util/error.ts#L83)

## Methods

### is()

> `static` **is**(`obj`): `obj is LiquidOptionError`

Defined in: [util/error.ts:88](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/util/error.ts#L88)

#### Parameters

##### obj

`unknown`

#### Returns

`obj is LiquidOptionError`
