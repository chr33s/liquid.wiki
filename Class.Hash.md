[@chr33s/liquid](../wiki/globals) / Hash

# Class: Hash

Defined in: [template/hash.ts:16](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/template/hash.ts#L16)

Key-Value Pairs Representing Tag Arguments
Example:
   For the markup `, foo:'bar', coo:2 reversed %}`,
   hash['foo'] === 'bar'
   hash['coo'] === 2
   hash['reversed'] === undefined

## Constructors

### Constructor

> **new Hash**(`input`, `jekyllStyle?`): `Hash`

Defined in: [template/hash.ts:19](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/template/hash.ts#L19)

#### Parameters

##### input

`string` \| [`Tokenizer`](../wiki/Class.Tokenizer)

##### jekyllStyle?

`string` \| `boolean`

#### Returns

`Hash`

## Properties

### hash

> **hash**: [`HashValueTokens`](../wiki/Internal.TypeAlias.HashValueTokens) = `{}`

Defined in: [template/hash.ts:17](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/template/hash.ts#L17)

## Methods

### render()

> **render**(`ctx`): `Generator`\<`unknown`, `Record`\<`string`, `any`\>, `unknown`\>

Defined in: [template/hash.ts:26](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/template/hash.ts#L26)

#### Parameters

##### ctx

[`Context`](../wiki/Class.Context)

#### Returns

`Generator`\<`unknown`, `Record`\<`string`, `any`\>, `unknown`\>
