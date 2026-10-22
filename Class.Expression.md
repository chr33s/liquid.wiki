[@chr33s/liquid](../wiki/globals) / Expression

# Class: Expression

Defined in: [render/expression.ts:31](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/render/expression.ts#L31)

## Constructors

### Constructor

> **new Expression**(`tokens`): `Expression`

Defined in: [render/expression.ts:34](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/render/expression.ts#L34)

#### Parameters

##### tokens

`Iterable`\<[`Token`](../wiki/Class.Token)\>

#### Returns

`Expression`

## Properties

### postfix

> `readonly` **postfix**: [`Token`](../wiki/Class.Token)[]

Defined in: [render/expression.ts:32](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/render/expression.ts#L32)

## Methods

### evaluate()

> **evaluate**(`ctx`, `lenient?`): `Generator`\<`unknown`, `unknown`, `unknown`\>

Defined in: [render/expression.ts:37](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/render/expression.ts#L37)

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

Defined in: [render/expression.ts:57](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/render/expression.ts#L57)

#### Returns

`boolean`
