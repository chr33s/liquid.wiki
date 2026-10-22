[@chr33s/liquid](../wiki/globals) / LiquidLookupError

# Class: LiquidLookupError

Defined in: [util/error.ts:104](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/util/error.ts#L104)

## Extends

- `Error`

## Constructors

### Constructor

> **new LiquidLookupError**(`message`): `LiquidLookupError`

Defined in: [util/error.ts:106](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/util/error.ts#L106)

#### Parameters

##### message

`string`

#### Returns

`LiquidLookupError`

#### Overrides

`Error.constructor`

## Properties

### code

> `readonly` **code**: `"ENOENT"` = `'ENOENT'`

Defined in: [util/error.ts:105](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/util/error.ts#L105)

## Methods

### is()

> `static` **is**(`obj`): `obj is LiquidLookupError`

Defined in: [util/error.ts:110](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/util/error.ts#L110)

#### Parameters

##### obj

`unknown`

#### Returns

`obj is LiquidLookupError`
