[@chr33s/liquid](../wiki/globals) / Context

# Class: Context

Defined in: [context/context.ts:25](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/context/context.ts#L25)

## Constructors

### Constructor

> **new Context**(`env?`, `opts?`, `renderOptions?`, `__namedParameters?`): `Context`

Defined in: [context/context.ts:82](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/context/context.ts#L82)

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

###### outputLengthLimit?

[`Limiter`](../wiki/Internal.Class.Limiter)

###### templateLimit?

[`Limiter`](../wiki/Internal.Class.Limiter)

#### Returns

`Context`

## Properties

### depthLimit

> **depthLimit**: [`Limiter`](../wiki/Internal.Class.Limiter)

Defined in: [context/context.ts:81](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/context/context.ts#L81)

***

### environments

> **environments**: [`Scope`](../wiki/TypeAlias.Scope)

Defined in: [context/context.ts:38](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/context/context.ts#L38)

user passed in scope
`{% increment %}`, `{% decrement %}` changes this scope,
whereas `{% capture %}`, `{% assign %}` only hide this scope

***

### globals

> **globals**: [`Scope`](../wiki/TypeAlias.Scope)

Defined in: [context/context.ts:42](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/context/context.ts#L42)

global scope used as fallback for missing variables

***

### opts

> **opts**: [`NormalizedFullOptions`](../wiki/Internal.Interface.NormalizedFullOptions)

Defined in: [context/context.ts:73](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/context/context.ts#L73)

The normalized liquid options object

***

### outputLengthLimit

> **outputLengthLimit**: [`Limiter`](../wiki/Internal.Class.Limiter)

Defined in: [context/context.ts:80](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/context/context.ts#L80)

***

### ownPropertyOnly

> **ownPropertyOnly**: `boolean`

Defined in: [context/context.ts:78](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/context/context.ts#L78)

***

### strictVariables

> **strictVariables**: `boolean`

Defined in: [context/context.ts:77](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/context/context.ts#L77)

Throw when accessing undefined variable?

***

### templateLimit

> **templateLimit**: [`Limiter`](../wiki/Internal.Class.Limiter)

Defined in: [context/context.ts:79](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/context/context.ts#L79)

## Accessors

### operation

#### Get Signature

> **get** **operation**(): [`Operation`](../wiki/Internal.Class.Operation) \| `undefined`

Defined in: [context/context.ts:46](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/context/context.ts#L46)

**`Internal`**

##### Returns

[`Operation`](../wiki/Internal.Class.Operation) \| `undefined`

***

### operationActive

#### Get Signature

> **get** **operationActive**(): `boolean`

Defined in: [context/context.ts:52](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/context/context.ts#L52)

**`Internal`**

##### Returns

`boolean`

***

### operationOptions

#### Get Signature

> **get** **operationOptions**(): [`OperationOptions`](../wiki/Interface.OperationOptions)

Defined in: [context/context.ts:67](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/context/context.ts#L67)

##### Returns

[`OperationOptions`](../wiki/Interface.OperationOptions)

***

### signal

#### Get Signature

> **get** **signal**(): `AbortSignal`

Defined in: [context/context.ts:64](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/context/context.ts#L64)

##### Returns

`AbortSignal`

## Methods

### \_get()

> **\_get**(`paths`): `IterableIterator`\<`unknown`\>

Defined in: [context/context.ts:126](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/context/context.ts#L126)

#### Parameters

##### paths

([`Drop`](../wiki/Class.Drop) \| [`PropertyKey`](../wiki/Internal.TypeAlias.PropertyKey))[]

#### Returns

`IterableIterator`\<`unknown`\>

***

### \_getFromScope()

> **\_getFromScope**(`scope`, `paths`, `strictVariables?`): `IterableIterator`\<`unknown`\>

Defined in: [context/context.ts:133](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/context/context.ts#L133)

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

Defined in: [context/context.ts:56](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/context/context.ts#L56)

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

Defined in: [context/context.ts:155](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/context/context.ts#L155)

#### Returns

[`Scope`](../wiki/TypeAlias.Scope)

***

### get()

> **get**(`paths`): `Promise`\<`unknown`\>

Defined in: [context/context.ts:118](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/context/context.ts#L118)

#### Parameters

##### paths

[`PropertyKey`](../wiki/Internal.TypeAlias.PropertyKey)[]

#### Returns

`Promise`\<`unknown`\>

***

### getAll()

> **getAll**(): [`Scope`](../wiki/TypeAlias.Scope)

Defined in: [context/context.ts:115](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/context/context.ts#L115)

#### Returns

[`Scope`](../wiki/TypeAlias.Scope)

***

### getFromScope()

> **getFromScope**(`scope`, `paths`): `Promise`\<`unknown`\>

Defined in: [context/context.ts:130](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/context/context.ts#L130)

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

Defined in: [context/context.ts:103](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/context/context.ts#L103)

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

Defined in: [context/context.ts:152](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/context/context.ts#L152)

#### Returns

[`Scope`](../wiki/TypeAlias.Scope) \| `undefined`

***

### push()

> **push**(`ctx`): [`Scope`](../wiki/TypeAlias.Scope)

Defined in: [context/context.ts:147](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/context/context.ts#L147)

#### Parameters

##### ctx

[`Scope`](../wiki/TypeAlias.Scope)

#### Returns

[`Scope`](../wiki/TypeAlias.Scope)

***

### readProperty()

> **readProperty**(`obj`, `key`): `any`

Defined in: [context/context.ts:187](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/context/context.ts#L187)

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

Defined in: [context/context.ts:112](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/context/context.ts#L112)

#### Parameters

##### keyValues

\[`string`, `any`\][]

#### Returns

`void`

***

### saveRegister()

> **saveRegister**(...`keys`): \[`string`, `any`\][]

Defined in: [context/context.ts:109](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/context/context.ts#L109)

#### Parameters

##### keys

...`string`[]

#### Returns

\[`string`, `any`\][]

***

### setRegister()

> **setRegister**(`key`, `value`): `any`

Defined in: [context/context.ts:106](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/context/context.ts#L106)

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

Defined in: [context/context.ts:158](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/context/context.ts#L158)

#### Parameters

##### scope?

#### Returns

`Context`
