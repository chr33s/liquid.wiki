[@chr33s/liquid](../wiki/globals) / LiquidLookupError

# Class: LiquidLookupError

Defined in: [util/error.ts:104](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/util/error.ts#L104)

## Extends

- `Error`

## Constructors

### Constructor

> **new LiquidLookupError**(`message`): `LiquidLookupError`

Defined in: [util/error.ts:106](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/util/error.ts#L106)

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

Defined in: [util/error.ts:105](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/util/error.ts#L105)

## Methods

### is()

> `static` **is**(`obj`): `obj is LiquidLookupError`

Defined in: [util/error.ts:110](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/util/error.ts#L110)

#### Parameters

##### obj

`unknown`

#### Returns

`obj is LiquidLookupError`
