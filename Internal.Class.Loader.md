[@chr33s/liquid](../wiki/globals) / [Internal](../wiki/Internal) / Loader

# Class: Loader

Defined in: [fs/loader.ts:18](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/fs/loader.ts#L18)

## Constructors

### Constructor

> **new Loader**(`options`): `Loader`

Defined in: [fs/loader.ts:22](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/fs/loader.ts#L22)

#### Parameters

##### options

[`LoaderOptions`](../wiki/Internal.Interface.LoaderOptions)

#### Returns

`Loader`

## Properties

### shouldLoadRelative

> **shouldLoadRelative**: (`referencedFile`) => `boolean`

Defined in: [fs/loader.ts:19](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/fs/loader.ts#L19)

#### Parameters

##### referencedFile

`string`

#### Returns

`boolean`

## Methods

### candidates()

> **candidates**(`file`, `dirs`, `currentFile?`): `Generator`\<`string`, `void`, `unknown`\>

Defined in: [fs/loader.ts:71](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/fs/loader.ts#L71)

#### Parameters

##### file

`string`

##### dirs

`string`[]

##### currentFile?

`string`

#### Returns

`Generator`\<`string`, `void`, `unknown`\>

***

### load()

> **load**(`file`, `type`, `currentFile?`, `options?`): `Generator`\<`unknown`, \{ `filepath`: `string`; `source`: `string`; \}, `any`\>

Defined in: [fs/loader.ts:43](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/fs/loader.ts#L43)

#### Parameters

##### file

`string`

##### type

[`LookupType`](../wiki/Enumeration.LookupType)

##### currentFile?

`string`

##### options?

[`FileReadOptions`](../wiki/Interface.FileReadOptions) = `{}`

#### Returns

`Generator`\<`unknown`, \{ `filepath`: `string`; `source`: `string`; \}, `any`\>
