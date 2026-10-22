[@chr33s/liquid](../wiki/globals) / Context

# Class: Context

Defined in: [context/context.ts:26](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/context/context.ts#L26)

## Constructors

### Constructor

> **new Context**(`env?`, `opts?`, `renderOptions?`, `__namedParameters?`): `Context`

Defined in: [context/context.ts:85](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/context/context.ts#L85)

#### Parameters

##### env?

`object` = `{}`

##### opts?

[`NormalizedFullOptions`](../wiki/Internal.Interface.NormalizedFullOptions) = `defaultOptions`

##### renderOptions?

[`RenderOptions`](../wiki/Interface.RenderOptions) = `{}`

##### \_\_namedParameters?

###### depthLimit?

[`Limiter`](../wiki/Internal.Class.Limiter)

###### liquid?

[`Liquid`](../wiki/Class.Liquid)

###### outputLengthLimit?

[`Limiter`](../wiki/Internal.Class.Limiter)

###### templateLimit?

[`Limiter`](../wiki/Internal.Class.Limiter)

#### Returns

`Context`

## Properties

### depthLimit

> **depthLimit**: [`Limiter`](../wiki/Internal.Class.Limiter)

Defined in: [context/context.ts:82](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/context/context.ts#L82)

***

### environments

> **environments**: [`Scope`](../wiki/TypeAlias.Scope)

Defined in: [context/context.ts:39](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/context/context.ts#L39)

user passed in scope
`{% increment %}`, `{% decrement %}` changes this scope,
whereas `{% capture %}`, `{% assign %}` only hide this scope

***

### globals

> **globals**: [`Scope`](../wiki/TypeAlias.Scope)

Defined in: [context/context.ts:43](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/context/context.ts#L43)

global scope used as fallback for missing variables

***

### liquid?

> `optional` **liquid?**: [`Liquid`](../wiki/Class.Liquid)

Defined in: [context/context.ts:84](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/context/context.ts#L84)

Used to resolve filters of parenthesized expressions at render time.

***

### opts

> **opts**: [`NormalizedFullOptions`](../wiki/Internal.Interface.NormalizedFullOptions)

Defined in: [context/context.ts:74](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/context/context.ts#L74)

The normalized liquid options object

***

### outputLengthLimit

> **outputLengthLimit**: [`Limiter`](../wiki/Internal.Class.Limiter)

Defined in: [context/context.ts:81](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/context/context.ts#L81)

***

### ownPropertyOnly

> **ownPropertyOnly**: `boolean`

Defined in: [context/context.ts:79](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/context/context.ts#L79)

***

### strictVariables

> **strictVariables**: `boolean`

Defined in: [context/context.ts:78](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/context/context.ts#L78)

Throw when accessing undefined variable?

***

### templateLimit

> **templateLimit**: [`Limiter`](../wiki/Internal.Class.Limiter)

Defined in: [context/context.ts:80](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/context/context.ts#L80)

## Accessors

### operation

#### Get Signature

> **get** **operation**(): [`Operation`](../wiki/Internal.Class.Operation) \| `undefined`

Defined in: [context/context.ts:47](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/context/context.ts#L47)

**`Internal`**

##### Returns

[`Operation`](../wiki/Internal.Class.Operation) \| `undefined`

***

### operationActive

#### Get Signature

> **get** **operationActive**(): `boolean`

Defined in: [context/context.ts:53](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/context/context.ts#L53)

**`Internal`**

##### Returns

`boolean`

***

### operationOptions

#### Get Signature

> **get** **operationOptions**(): [`OperationOptions`](../wiki/Interface.OperationOptions)

Defined in: [context/context.ts:68](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/context/context.ts#L68)

##### Returns

[`OperationOptions`](../wiki/Interface.OperationOptions)

***

### signal

#### Get Signature

> **get** **signal**(): `AbortSignal`

Defined in: [context/context.ts:65](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/context/context.ts#L65)

##### Returns

`AbortSignal`

## Methods

### \_get()

> **\_get**(`paths`): `IterableIterator`\<`unknown`\>

Defined in: [context/context.ts:131](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/context/context.ts#L131)

#### Parameters

##### paths

([`Drop`](../wiki/Class.Drop) \| [`PropertyKey`](../wiki/Internal.TypeAlias.PropertyKey))[]

#### Returns

`IterableIterator`\<`unknown`\>

***

### \_getFromScope()

> **\_getFromScope**(`scope`, `paths`, `strictVariables?`): `IterableIterator`\<`unknown`\>

Defined in: [context/context.ts:138](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/context/context.ts#L138)

#### Parameters

##### scope

`unknown`

##### paths

`string` \| ([`Drop`](../wiki/Class.Drop) \| [`PropertyKey`](../wiki/Internal.TypeAlias.PropertyKey))[]

##### strictVariables?

`boolean` = `...`

#### Returns

`IterableIterator`\<`unknown`\>

***

### bind()

> **bind**\<`T`\>(`owner`, `task`): `Generator`\<`unknown`, `T`, `T`\>

Defined in: [context/context.ts:57](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/context/context.ts#L57)

**`Internal`**

#### Type Parameters

##### T

`T`

#### Parameters

##### owner

[`Operation`](../wiki/Internal.Class.Operation)

##### task

`IterableIterator`\<`T`\>

#### Returns

`Generator`\<`unknown`, `T`, `T`\>

***

### bottom()

> **bottom**(): [`Scope`](../wiki/TypeAlias.Scope)

Defined in: [context/context.ts:160](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/context/context.ts#L160)

#### Returns

[`Scope`](../wiki/TypeAlias.Scope)

***

### get()

> **get**(`paths`): `Promise`\<`unknown`\>

Defined in: [context/context.ts:123](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/context/context.ts#L123)

#### Parameters

##### paths

[`PropertyKey`](../wiki/Internal.TypeAlias.PropertyKey)[]

#### Returns

`Promise`\<`unknown`\>

***

### getAll()

> **getAll**(): [`Scope`](../wiki/TypeAlias.Scope)

Defined in: [context/context.ts:120](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/context/context.ts#L120)

#### Returns

[`Scope`](../wiki/TypeAlias.Scope)

***

### getFromScope()

> **getFromScope**(`scope`, `paths`): `Promise`\<`unknown`\>

Defined in: [context/context.ts:135](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/context/context.ts#L135)

#### Parameters

##### scope

`unknown`

##### paths

`string` \| [`PropertyKey`](../wiki/Internal.TypeAlias.PropertyKey)[]

#### Returns

`Promise`\<`unknown`\>

***

### getRegister()

> **getRegister**\<`T`\>(`key`, `defaultValue?`): `T`

Defined in: [context/context.ts:108](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/context/context.ts#L108)

#### Type Parameters

##### T

`T`

#### Parameters

##### key

`string`

##### defaultValue?

`T` = `...`

#### Returns

`T`

***

### pop()

> **pop**(): [`Scope`](../wiki/TypeAlias.Scope) \| `undefined`

Defined in: [context/context.ts:157](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/context/context.ts#L157)

#### Returns

[`Scope`](../wiki/TypeAlias.Scope) \| `undefined`

***

### push()

> **push**(`ctx`): [`Scope`](../wiki/TypeAlias.Scope)

Defined in: [context/context.ts:152](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/context/context.ts#L152)

#### Parameters

##### ctx

[`Scope`](../wiki/TypeAlias.Scope)

#### Returns

[`Scope`](../wiki/TypeAlias.Scope)

***

### readProperty()

> **readProperty**(`obj`, `key`): `any`

Defined in: [context/context.ts:193](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/context/context.ts#L193)

#### Parameters

##### obj

[`Scope`](../wiki/TypeAlias.Scope)

##### key

[`Drop`](../wiki/Class.Drop) \| [`PropertyKey`](../wiki/Internal.TypeAlias.PropertyKey)

#### Returns

`any`

***

### restoreRegister()

> **restoreRegister**(`keyValues`): `void`

Defined in: [context/context.ts:117](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/context/context.ts#L117)

#### Parameters

##### keyValues

\[`string`, `any`\][]

#### Returns

`void`

***

### saveRegister()

> **saveRegister**(...`keys`): \[`string`, `any`\][]

Defined in: [context/context.ts:114](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/context/context.ts#L114)

#### Parameters

##### keys

...`string`[]

#### Returns

\[`string`, `any`\][]

***

### setRegister()

> **setRegister**(`key`, `value`): `any`

Defined in: [context/context.ts:111](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/context/context.ts#L111)

#### Parameters

##### key

`string`

##### value

`any`

#### Returns

`any`

***

### spawn()

> **spawn**(`scope?`): `Context`

Defined in: [context/context.ts:163](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/context/context.ts#L163)

#### Parameters

##### scope?

\{ \}

#### Returns

`Context`
