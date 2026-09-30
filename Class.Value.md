[@chr33s/liquid](../wiki/globals) / Value

# Class: Value

Defined in: [template/value.ts:8](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/template/value.ts#L8)

## Constructors

### Constructor

> **new Value**(`input`, `liquid`): `Value`

Defined in: [template/value.ts:15](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/template/value.ts#L15)

#### Parameters

##### input

`string` \| [`FilteredValueToken`](../wiki/Internal.Class.FilteredValueToken)

the value to be valuated, eg.: "foobar" | truncate: 3

##### liquid

[`Liquid`](../wiki/Class.Liquid)

#### Returns

`Value`

## Properties

### filters

> `readonly` **filters**: [`Filter`](../wiki/Class.Filter)[] = `[]`

Defined in: [template/value.ts:9](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/template/value.ts#L9)

***

### initial

> `readonly` **initial**: [`Expression`](../wiki/Class.Expression)

Defined in: [template/value.ts:10](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/template/value.ts#L10)

## Methods

### value()

> **value**(`ctx`, `lenient?`): `Generator`\<`unknown`, `unknown`, `unknown`\>

Defined in: [template/value.ts:22](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/template/value.ts#L22)

#### Parameters

##### ctx

[`Context`](../wiki/Class.Context)

##### lenient?

`boolean`

#### Returns

`Generator`\<`unknown`, `unknown`, `unknown`\>
