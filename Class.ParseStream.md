[@chr33s/liquid](../wiki/globals) / ParseStream

# Class: ParseStream\<T\>

Defined in: [parser/parse-stream.ts:7](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/parser/parse-stream.ts#L7)

## Type Parameters

### T

`T` *extends* [`Token`](../wiki/Class.Token) = [`TopLevelToken`](../wiki/TypeAlias.TopLevelToken)

## Constructors

### Constructor

> **new ParseStream**\<`T`\>(`tokens`, `parseToken`): `ParseStream`\<`T`\>

Defined in: [parser/parse-stream.ts:13](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/parser/parse-stream.ts#L13)

#### Parameters

##### tokens

`T`[]

##### parseToken

[`ParseToken`](../wiki/Internal.TypeAlias.ParseToken)\<`T`\>

#### Returns

`ParseStream`\<`T`\>

## Methods

### on()

> **on**\<`T2`\>(`name`, `cb`): `ParseStream`\<`T`\>

Defined in: [parser/parse-stream.ts:17](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/parser/parse-stream.ts#L17)

#### Type Parameters

##### T2

`T2` *extends* [`Template`](../wiki/Interface.Template) \| [`Token`](../wiki/Class.Token) \| `undefined`

#### Parameters

##### name

`string`

##### cb

(`this`, `arg`) => `void`

#### Returns

`ParseStream`\<`T`\>

***

### start()

> **start**(): `ParseStream`\<`T`\>

Defined in: [parser/parse-stream.ts:28](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/parser/parse-stream.ts#L28)

#### Returns

`ParseStream`\<`T`\>

***

### stop()

> **stop**(): `ParseStream`\<`T`\>

Defined in: [parser/parse-stream.ts:42](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/parser/parse-stream.ts#L42)

#### Returns

`ParseStream`\<`T`\>
