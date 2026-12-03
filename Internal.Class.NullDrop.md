[@chr33s/liquid](../wiki/globals) / [Internal](../wiki/Internal) / NullDrop

# Class: NullDrop

Defined in: [drop/null-drop.ts:5](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/drop/null-drop.ts#L5)

## Extends

- [`Drop`](../wiki/Class.Drop)

## Implements

- [`Comparable`](../wiki/Interface.Comparable)

## Indexable

> \[`key`: `string`\]: `any`

## Constructors

### Constructor

> **new NullDrop**(): `NullDrop`

#### Returns

`NullDrop`

#### Inherited from

[`Drop`](../wiki/Class.Drop).[`constructor`](../wiki/Class.Drop#constructor)

## Methods

### equals()

> **equals**(`value`): `Generator`\<`unknown`, `boolean`, `any`\>

Defined in: [drop/null-drop.ts:6](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/drop/null-drop.ts#L6)

#### Parameters

##### value

`any`

#### Returns

`Generator`\<`unknown`, `boolean`, `any`\>

#### Implementation of

[`Comparable`](../wiki/Interface.Comparable).[`equals`](../wiki/Interface.Comparable#equals)

***

### geq()

> **geq**(): `boolean`

Defined in: [drop/null-drop.ts:12](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/drop/null-drop.ts#L12)

#### Returns

`boolean`

#### Implementation of

[`Comparable`](../wiki/Interface.Comparable).[`geq`](../wiki/Interface.Comparable#geq)

***

### gt()

> **gt**(): `boolean`

Defined in: [drop/null-drop.ts:9](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/drop/null-drop.ts#L9)

#### Returns

`boolean`

#### Implementation of

[`Comparable`](../wiki/Interface.Comparable).[`gt`](../wiki/Interface.Comparable#gt)

***

### leq()

> **leq**(): `boolean`

Defined in: [drop/null-drop.ts:18](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/drop/null-drop.ts#L18)

#### Returns

`boolean`

#### Implementation of

[`Comparable`](../wiki/Interface.Comparable).[`leq`](../wiki/Interface.Comparable#leq)

***

### liquidMethodMissing()

> **liquidMethodMissing**(`key`, `context`): `any`

Defined in: [drop/drop.ts:5](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/drop/drop.ts#L5)

#### Parameters

##### key

`string` \| `number`

##### context

[`Context`](../wiki/Class.Context)

#### Returns

`any`

#### Inherited from

[`Drop`](../wiki/Class.Drop).[`liquidMethodMissing`](../wiki/Class.Drop#liquidmethodmissing)

***

### lt()

> **lt**(): `boolean`

Defined in: [drop/null-drop.ts:15](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/drop/null-drop.ts#L15)

#### Returns

`boolean`

#### Implementation of

[`Comparable`](../wiki/Interface.Comparable).[`lt`](../wiki/Interface.Comparable#lt)

***

### valueOf()

> **valueOf**(): `null`

Defined in: [drop/null-drop.ts:21](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/drop/null-drop.ts#L21)

Returns the primitive value of the specified object.

#### Returns

`null`
