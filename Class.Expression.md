[@chr33s/liquid](../wiki/globals) / Expression

# Class: Expression

Defined in: [render/expression.ts:27](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/render/expression.ts#L27)

## Constructors

### Constructor

> **new Expression**(`tokens`): `Expression`

Defined in: [render/expression.ts:30](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/render/expression.ts#L30)

#### Parameters

##### tokens

`IterableIterator`\<[`Token`](../wiki/Class.Token)\>

#### Returns

`Expression`

## Properties

### postfix

> `readonly` **postfix**: [`Token`](../wiki/Class.Token)[]

Defined in: [render/expression.ts:28](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/render/expression.ts#L28)

## Methods

### evaluate()

> **evaluate**(`ctx`, `lenient?`): `Generator`\<`unknown`, `unknown`, `unknown`\>

Defined in: [render/expression.ts:33](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/render/expression.ts#L33)

#### Parameters

##### ctx

[`Context`](../wiki/Class.Context)

##### lenient?

`boolean`

#### Returns

`Generator`\<`unknown`, `unknown`, `unknown`\>

***

### valid()

> **valid**(): `boolean`

Defined in: [render/expression.ts:53](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/render/expression.ts#L53)

#### Returns

`boolean`
