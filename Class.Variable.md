[@chr33s/liquid](../wiki/globals) / Variable

# Class: Variable

Defined in: [template/analysis.ts:35](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/template/analysis.ts#L35)

A variable's segments and location, which can be coerced to a string.

## Constructors

### Constructor

> **new Variable**(`segments`, `location`): `Variable`

Defined in: [template/analysis.ts:36](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/template/analysis.ts#L36)

#### Parameters

##### segments

(`string` \| `number` \| `Variable`)[]

##### location

[`VariableLocation`](../wiki/Interface.VariableLocation)

#### Returns

`Variable`

## Properties

### location

> `readonly` **location**: [`VariableLocation`](../wiki/Interface.VariableLocation)

Defined in: [template/analysis.ts:38](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/template/analysis.ts#L38)

***

### segments

> `readonly` **segments**: (`string` \| `number` \| `Variable`)[]

Defined in: [template/analysis.ts:37](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/template/analysis.ts#L37)

## Methods

### toArray()

> **toArray**(): [`SegmentArray`](../wiki/Internal.TypeAlias.SegmentArray)

Defined in: [template/analysis.ts:46](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/template/analysis.ts#L46)

Return this variable's segments as an array, possibly with nested arrays for nested paths.

#### Returns

[`SegmentArray`](../wiki/Internal.TypeAlias.SegmentArray)

***

### toString()

> **toString**(): `string`

Defined in: [template/analysis.ts:41](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/template/analysis.ts#L41)

#### Returns

`string`
