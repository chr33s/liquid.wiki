[@chr33s/liquid](../wiki/globals) / [Internal](../wiki/Internal) / BlankDrop

# Class: BlankDrop

Defined in: [drop/blank-drop.ts:4](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/drop/blank-drop.ts#L4)

## Extends

- [`EmptyDrop`](../wiki/Internal.Class.EmptyDrop)

## Indexable

> \[`key`: `string`\]: `any`

## Constructors

### Constructor

> **new BlankDrop**(): `BlankDrop`

#### Returns

`BlankDrop`

#### Inherited from

[`EmptyDrop`](../wiki/Internal.Class.EmptyDrop).[`constructor`](../wiki/Internal.Class.EmptyDrop#constructor)

## Methods

### equals()

> **equals**(`value`): `Generator`\<`unknown`, `boolean`, `any`\>

Defined in: [drop/blank-drop.ts:5](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/drop/blank-drop.ts#L5)

#### Parameters

##### value

`any`

#### Returns

`Generator`\<`unknown`, `boolean`, `any`\>

#### Overrides

[`EmptyDrop`](../wiki/Internal.Class.EmptyDrop).[`equals`](../wiki/Internal.Class.EmptyDrop#equals)

***

### geq()

> **geq**(): `boolean`

Defined in: [drop/empty-drop.ts:16](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/drop/empty-drop.ts#L16)

#### Returns

`boolean`

#### Inherited from

[`EmptyDrop`](../wiki/Internal.Class.EmptyDrop).[`geq`](../wiki/Internal.Class.EmptyDrop#geq)

***

### gt()

> **gt**(): `boolean`

Defined in: [drop/empty-drop.ts:13](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/drop/empty-drop.ts#L13)

#### Returns

`boolean`

#### Inherited from

[`EmptyDrop`](../wiki/Internal.Class.EmptyDrop).[`gt`](../wiki/Internal.Class.EmptyDrop#gt)

***

### leq()

> **leq**(): `boolean`

Defined in: [drop/empty-drop.ts:22](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/drop/empty-drop.ts#L22)

#### Returns

`boolean`

#### Inherited from

[`EmptyDrop`](../wiki/Internal.Class.EmptyDrop).[`leq`](../wiki/Internal.Class.EmptyDrop#leq)

***

### liquidMethodMissing()

> **liquidMethodMissing**(`key`, `context`): `any`

Defined in: [drop/drop.ts:5](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/drop/drop.ts#L5)

#### Parameters

##### key

`string` \| `number`

##### context

[`Context`](../wiki/Class.Context)

#### Returns

`any`

#### Inherited from

[`EmptyDrop`](../wiki/Internal.Class.EmptyDrop).[`liquidMethodMissing`](../wiki/Internal.Class.EmptyDrop#liquidmethodmissing)

***

### lt()

> **lt**(): `boolean`

Defined in: [drop/empty-drop.ts:19](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/drop/empty-drop.ts#L19)

#### Returns

`boolean`

#### Inherited from

[`EmptyDrop`](../wiki/Internal.Class.EmptyDrop).[`lt`](../wiki/Internal.Class.EmptyDrop#lt)

***

### valueOf()

> **valueOf**(): `string`

Defined in: [drop/empty-drop.ts:25](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/drop/empty-drop.ts#L25)

Returns the primitive value of the specified object.

#### Returns

`string`

#### Inherited from

[`EmptyDrop`](../wiki/Internal.Class.EmptyDrop).[`valueOf`](../wiki/Internal.Class.EmptyDrop#valueof)

***

### is()

> `static` **is**(`value`): `value is BlankDrop`

Defined in: [drop/blank-drop.ts:11](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/drop/blank-drop.ts#L11)

#### Parameters

##### value

`unknown`

#### Returns

`value is BlankDrop`

#### Overrides

[`EmptyDrop`](../wiki/Internal.Class.EmptyDrop).[`is`](../wiki/Internal.Class.EmptyDrop#is)
