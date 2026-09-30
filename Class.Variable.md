[@chr33s/liquid](../wiki/globals) / Variable

# Class: Variable

Defined in: [template/analysis.ts:34](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/template/analysis.ts#L34)

A variable's segments and location, which can be coerced to a string.

## Constructors

### Constructor

> **new Variable**(`segments`, `location`): `Variable`

Defined in: [template/analysis.ts:35](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/template/analysis.ts#L35)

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

Defined in: [template/analysis.ts:37](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/template/analysis.ts#L37)

***

### segments

> `readonly` **segments**: (`string` \| `number` \| `Variable`)[]

Defined in: [template/analysis.ts:36](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/template/analysis.ts#L36)

## Methods

### toArray()

> **toArray**(): [`SegmentArray`](../wiki/Internal.TypeAlias.SegmentArray)

Defined in: [template/analysis.ts:45](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/template/analysis.ts#L45)

Return this variable's segments as an array, possibly with nested arrays for nested paths.

#### Returns

[`SegmentArray`](../wiki/Internal.TypeAlias.SegmentArray)

***

### toString()

> **toString**(): `string`

Defined in: [template/analysis.ts:40](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/template/analysis.ts#L40)

#### Returns

`string`
