[@chr33s/liquid](../wiki/globals) / [Internal](../wiki/Internal) / EmptyDrop

# Class: EmptyDrop

Defined in: [drop/empty-drop.ts:5](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/drop/empty-drop.ts#L5)

## Extends

- [`Drop`](../wiki/Class.Drop)

## Extended by

- [`BlankDrop`](../wiki/Internal.Class.BlankDrop)

## Implements

- [`Comparable`](../wiki/Interface.Comparable)

## Indexable

> \[`key`: `string`\]: `any`

## Constructors

### Constructor

> **new EmptyDrop**(): `EmptyDrop`

#### Returns

`EmptyDrop`

#### Inherited from

[`Drop`](../wiki/Class.Drop).[`constructor`](../wiki/Class.Drop#constructor)

## Methods

### equals()

> **equals**(`value`): `Generator`\<`unknown`, `boolean`, `any`\>

Defined in: [drop/empty-drop.ts:6](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/drop/empty-drop.ts#L6)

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

Defined in: [drop/empty-drop.ts:16](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/drop/empty-drop.ts#L16)

#### Returns

`boolean`

#### Implementation of

[`Comparable`](../wiki/Interface.Comparable).[`geq`](../wiki/Interface.Comparable#geq)

***

### gt()

> **gt**(): `boolean`

Defined in: [drop/empty-drop.ts:13](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/drop/empty-drop.ts#L13)

#### Returns

`boolean`

#### Implementation of

[`Comparable`](../wiki/Interface.Comparable).[`gt`](../wiki/Interface.Comparable#gt)

***

### leq()

> **leq**(): `boolean`

Defined in: [drop/empty-drop.ts:22](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/drop/empty-drop.ts#L22)

#### Returns

`boolean`

#### Implementation of

[`Comparable`](../wiki/Interface.Comparable).[`leq`](../wiki/Interface.Comparable#leq)

***

### liquidMethodMissing()

> **liquidMethodMissing**(`key`, `context`): `any`

Defined in: [drop/drop.ts:5](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/drop/drop.ts#L5)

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

Defined in: [drop/empty-drop.ts:19](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/drop/empty-drop.ts#L19)

#### Returns

`boolean`

#### Implementation of

[`Comparable`](../wiki/Interface.Comparable).[`lt`](../wiki/Interface.Comparable#lt)

***

### valueOf()

> **valueOf**(): `string`

Defined in: [drop/empty-drop.ts:25](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/drop/empty-drop.ts#L25)

Returns the primitive value of the specified object.

#### Returns

`string`

***

### is()

> `static` **is**(`value`): `value is EmptyDrop`

Defined in: [drop/empty-drop.ts:28](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/drop/empty-drop.ts#L28)

#### Parameters

##### value

`unknown`

#### Returns

`value is EmptyDrop`
