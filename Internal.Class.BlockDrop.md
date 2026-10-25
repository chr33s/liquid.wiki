[@chr33s/liquid](../wiki/globals) / [Internal](../wiki/Internal) / BlockDrop

# Class: BlockDrop

Defined in: [drop/block-drop.ts:5](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/drop/block-drop.ts#L5)

## Extends

- [`Drop`](../wiki/Class.Drop)

## Indexable

> \[`key`: `string`\]: `any`

## Constructors

### Constructor

> **new BlockDrop**(`superBlockRender?`, `ctx?`): `BlockDrop`

Defined in: [drop/block-drop.ts:6](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/drop/block-drop.ts#L6)

#### Parameters

##### superBlockRender?

(`emitter`) => `string` \| `IterableIterator`\<`unknown`, `any`, `any`\>

##### ctx?

[`Context`](../wiki/Class.Context)

#### Returns

`BlockDrop`

#### Overrides

[`Drop`](../wiki/Class.Drop).[`constructor`](../wiki/Class.Drop#constructor)

## Methods

### liquidMethodMissing()

> **liquidMethodMissing**(`key`, `context`): `any`

Defined in: [drop/drop.ts:5](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/drop/drop.ts#L5)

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

### super()

> **super**(): `IterableIterator`\<`unknown`\>

Defined in: [drop/block-drop.ts:17](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/drop/block-drop.ts#L17)

Provide parent access in child block by
{{ block.super }}

#### Returns

`IterableIterator`\<`unknown`\>
