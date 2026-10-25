[@chr33s/liquid](../wiki/globals) / Liquid

# Class: Liquid

Defined in: [liquid.ts:39](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L39)

Liquid template engine.

Caller API: `parse`, `render`, `parseAndRender`, `parseFile`, `renderFile`, `renderToStream`, `renderFileToStream`, `evalValue`, `analyze`, `parseAndAnalyze`, the variable projection methods, `registerTag`, `registerFilter`, `unregisterTag`, `unregisterFilter`, `plugin`, and `express`.
`analyze()` returns the [StaticAnalysis](../wiki/Interface.StaticAnalysis) contract. The variable methods are projections of that result.

Extension protocol: the generator methods (`_render`, `_parseAndRender`, `_parseFile`, `_parsePartialFile`, `_parseLayoutFile`, `_renderFile`, `_evalValue`), [Tag](../wiki/Class.Tag), [FS](../wiki/Interface.FS), and [Emitter](../wiki/Interface.Emitter). Tags, filters, and filesystem methods may return a value, a Promise, or a generator.
Rendering the same [Context](../wiki/Class.Context) again is not a retry: `assign`, `increment`, and `decrement` mutate that scope.

## Constructors

### Constructor

> **new Liquid**(`opts?`): `Liquid`

Defined in: [liquid.ts:53](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L53)

#### Parameters

##### opts?

[`LiquidOptions`](../wiki/Interface.LiquidOptions) = `{}`

#### Returns

`Liquid`

## Properties

### filters

> `readonly` **filters**: `Record`\<`string`, [`FilterImplOptions`](../wiki/TypeAlias.FilterImplOptions)\>

Defined in: [liquid.ts:49](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L49)

***

### options

> `readonly` **options**: [`NormalizedFullOptions`](../wiki/Internal.Interface.NormalizedFullOptions)

Defined in: [liquid.ts:42](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L42)

***

### ~~parser~~

> `readonly` **parser**: [`Parser`](../wiki/Class.Parser)

Defined in: [liquid.ts:48](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L48)

#### Deprecated

will be removed. Custom tags receive the parser as the fourth constructor argument, not from this field.

***

### pendingLoads

> `readonly` **pendingLoads**: `Map`\<`string`, `Promise`\<[`Template`](../wiki/Interface.Template)[]\>\>

Defined in: [liquid.ts:41](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L41)

**`Internal`**

***

### renderer

> `readonly` **renderer**: [`Render`](../wiki/Internal.Class.Render)

Defined in: [liquid.ts:44](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L44)

Unstable. Not part of the supported caller or extension API.

***

### tags

> `readonly` **tags**: `Record`\<`string`, [`TagClass`](../wiki/Internal.Interface.TagClass)\>

Defined in: [liquid.ts:50](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L50)

## Methods

### \_evalValue()

> **\_evalValue**(`str`, `scope?`, `options?`): `IterableIterator`\<`any`\>

Defined in: [liquid.ts:135](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L135)

Extension protocol. Generator form of `evalValue`.

#### Parameters

##### str

`string`

##### scope?

`object` \| [`Context`](../wiki/Class.Context)

##### options?

[`OperationOptions`](../wiki/Interface.OperationOptions) = `{}`

#### Returns

`IterableIterator`\<`any`\>

***

### \_parseAndRender()

> **\_parseAndRender**(`html`, `scope`, `renderOptions`): `IterableIterator`\<`any`\>

Defined in: [liquid.ts:85](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L85)

Extension protocol. Generator form of `parseAndRender`.

#### Parameters

##### html

`string`

##### scope

`object` \| [`Context`](../wiki/Class.Context) \| `undefined`

##### renderOptions

[`RenderOptions`](../wiki/Interface.RenderOptions)

#### Returns

`IterableIterator`\<`any`\>

***

### \_parseFile()

> **\_parseFile**(`file`, `lookupType?`, `currentFile?`, `options?`): `Generator`\<`unknown`, [`Template`](../wiki/Interface.Template)[], [`Template`](../wiki/Interface.Template)[]\>

Defined in: [liquid.ts:106](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L106)

Extension protocol. Generator form of `parseFile`.

#### Parameters

##### file

`string`

##### lookupType?

[`LookupType`](../wiki/Enumeration.LookupType)

##### currentFile?

`string`

##### options?

[`OperationOptions`](../wiki/Interface.OperationOptions)

#### Returns

`Generator`\<`unknown`, [`Template`](../wiki/Interface.Template)[], [`Template`](../wiki/Interface.Template)[]\>

***

### \_parseLayoutFile()

> **\_parseLayoutFile**(`file`, `currentFile?`, `options?`): `Generator`\<`unknown`, [`Template`](../wiki/Interface.Template)[], [`Template`](../wiki/Interface.Template)[]\>

Defined in: [liquid.ts:102](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L102)

Extension protocol. Generator form of parsing a layout.

#### Parameters

##### file

`string`

##### currentFile?

`string`

##### options?

[`OperationOptions`](../wiki/Interface.OperationOptions)

#### Returns

`Generator`\<`unknown`, [`Template`](../wiki/Interface.Template)[], [`Template`](../wiki/Interface.Template)[]\>

***

### \_parsePartialFile()

> **\_parsePartialFile**(`file`, `currentFile?`, `options?`): `Generator`\<`unknown`, [`Template`](../wiki/Interface.Template)[], [`Template`](../wiki/Interface.Template)[]\>

Defined in: [liquid.ts:98](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L98)

Extension protocol. Generator form of parsing a partial.

#### Parameters

##### file

`string`

##### currentFile?

`string`

##### options?

[`OperationOptions`](../wiki/Interface.OperationOptions)

#### Returns

`Generator`\<`unknown`, [`Template`](../wiki/Interface.Template)[], [`Template`](../wiki/Interface.Template)[]\>

***

### \_render()

> **\_render**(`tpl`, `scope`, `renderOptions?`, `emitter?`): `IterableIterator`\<`any`\>

Defined in: [liquid.ts:66](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L66)

Extension protocol. Generator form of `render`.

#### Parameters

##### tpl

[`Template`](../wiki/Interface.Template)[]

##### scope

`object` \| [`Context`](../wiki/Class.Context) \| `undefined`

##### renderOptions?

[`RenderOptions`](../wiki/Interface.RenderOptions) = `{}`

##### emitter?

[`Emitter`](../wiki/Interface.Emitter)

#### Returns

`IterableIterator`\<`any`\>

***

### \_renderFile()

> **\_renderFile**(`file`, `ctx`, `renderFileOptions`): `Generator`\<`any`\>

Defined in: [liquid.ts:113](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L113)

Extension protocol. Generator form of `renderFile`.

#### Parameters

##### file

`string`

##### ctx

`object` \| [`Context`](../wiki/Class.Context) \| `undefined`

##### renderFileOptions

[`RenderFileOptions`](../wiki/Interface.RenderFileOptions)

#### Returns

`Generator`\<`any`\>

***

### analyze()

> **analyze**(`template`, `options?`): `Promise`\<[`StaticAnalysis`](../wiki/Interface.StaticAnalysis)\>

Defined in: [liquid.ts:264](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L264)

Analysis contract. `variables`, `fullVariables`, `variableSegments`, `globalVariables`, `globalFullVariables`, and `globalVariableSegments` are projections of this result.

#### Parameters

##### template

[`Template`](../wiki/Interface.Template)[]

##### options?

[`StaticAnalysisOptions`](../wiki/Interface.StaticAnalysisOptions) = `{}`

#### Returns

`Promise`\<[`StaticAnalysis`](../wiki/Interface.StaticAnalysis)\>

***

### evalValue()

> **evalValue**(`str`, `scope?`, `options?`): `Promise`\<`unknown`\>

Defined in: [liquid.ts:141](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L141)

#### Parameters

##### str

`string`

##### scope?

`object` \| [`Context`](../wiki/Class.Context)

##### options?

[`OperationOptions`](../wiki/Interface.OperationOptions)

#### Returns

`Promise`\<`unknown`\>

***

### express()

> **express**(): (`this`, `filePath`, `ctx`, `callback`) => `void`

Defined in: [liquid.ts:235](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L235)

Express view callback. The first call prepends that view's `root` onto this engine's `root`, `layouts`, and `partials`.
Later renders on this engine, including `renderFile()`, use those paths. The object passed to the constructor is not modified.

#### Returns

(`this`, `filePath`, `ctx`, `callback`) => `void`

***

### fullVariables()

> **fullVariables**(`template`, `options?`): `Promise`\<`string`[]\>

Defined in: [liquid.ts:293](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L293)

Return an array of all variables including their properties/paths.

#### Parameters

##### template

`string` \| [`Template`](../wiki/Interface.Template)[]

##### options?

[`StaticAnalysisOptions`](../wiki/Interface.StaticAnalysisOptions) = `{}`

#### Returns

`Promise`\<`string`[]\>

***

### globalFullVariables()

> **globalFullVariables**(`template`, `options?`): `Promise`\<`string`[]\>

Defined in: [liquid.ts:313](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L313)

Return an array of all expected context variables including their properties/paths.

#### Parameters

##### template

`string` \| [`Template`](../wiki/Interface.Template)[]

##### options?

[`StaticAnalysisOptions`](../wiki/Interface.StaticAnalysisOptions) = `{}`

#### Returns

`Promise`\<`string`[]\>

***

### globalVariables()

> **globalVariables**(`template`, `options?`): `Promise`\<`string`[]\>

Defined in: [liquid.ts:308](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L308)

Return an array of all expected context variables without their properties.

#### Parameters

##### template

`string` \| [`Template`](../wiki/Interface.Template)[]

##### options?

[`StaticAnalysisOptions`](../wiki/Interface.StaticAnalysisOptions) = `{}`

#### Returns

`Promise`\<`string`[]\>

***

### globalVariableSegments()

> **globalVariableSegments**(`template`, `options?`): `Promise`\<[`SegmentArray`](../wiki/Internal.TypeAlias.SegmentArray)[]\>

Defined in: [liquid.ts:322](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L322)

Return an array of all expected context variables, each as an array of properties/segments.

#### Parameters

##### template

`string` \| [`Template`](../wiki/Interface.Template)[]

##### options?

[`StaticAnalysisOptions`](../wiki/Interface.StaticAnalysisOptions) = `{}`

#### Returns

`Promise`\<[`SegmentArray`](../wiki/Internal.TypeAlias.SegmentArray)[]\>

***

### parse()

> **parse**(`html`, `filepath?`): [`Template`](../wiki/Interface.Template)[]

Defined in: [liquid.ts:60](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L60)

#### Parameters

##### html

`string`

##### filepath?

`string`

#### Returns

[`Template`](../wiki/Interface.Template)[]

***

### parseAndAnalyze()

> **parseAndAnalyze**(`html`, `filename?`, `options?`): `Promise`\<[`StaticAnalysis`](../wiki/Interface.StaticAnalysis)\>

Defined in: [liquid.ts:268](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L268)

#### Parameters

##### html

`string`

##### filename?

`string`

##### options?

[`StaticAnalysisOptions`](../wiki/Interface.StaticAnalysisOptions) = `{}`

#### Returns

`Promise`\<[`StaticAnalysis`](../wiki/Interface.StaticAnalysis)\>

***

### parseAndRender()

> **parseAndRender**(`html`, `scope?`, `renderOptions?`): `Promise`\<`string`\>

Defined in: [liquid.ts:93](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L93)

#### Parameters

##### html

`string`

##### scope?

`object` \| [`Context`](../wiki/Class.Context)

##### renderOptions?

[`RenderOptions`](../wiki/Interface.RenderOptions)

#### Returns

`Promise`\<`string`\>

***

### parseFile()

> **parseFile**(`file`, `lookupType?`, `options?`): `Promise`\<[`Template`](../wiki/Interface.Template)[]\>

Defined in: [liquid.ts:109](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L109)

#### Parameters

##### file

`string`

##### lookupType?

[`LookupType`](../wiki/Enumeration.LookupType)

##### options?

[`OperationOptions`](../wiki/Interface.OperationOptions)

#### Returns

`Promise`\<[`Template`](../wiki/Interface.Template)[]\>

***

### plugin()

> **plugin**(`plugin`): `void`

Defined in: [liquid.ts:228](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L228)

#### Parameters

##### plugin

(`this`, `L`) => `void`

#### Returns

`void`

***

### registerFilter()

> **registerFilter**(`name`, `filter`): `void`

Defined in: [liquid.ts:216](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L216)

#### Parameters

##### name

`string`

##### filter

[`FilterImplOptions`](../wiki/TypeAlias.FilterImplOptions)

#### Returns

`void`

***

### registerTag()

> **registerTag**(`name`, `tag`): `void`

Defined in: [liquid.ts:222](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L222)

#### Parameters

##### name

`string`

##### tag

[`TagClass`](../wiki/Internal.Interface.TagClass)

#### Returns

`void`

***

### render()

> **render**(`tpl`, `scope?`, `renderOptions?`): `Promise`\<`string`\>

Defined in: [liquid.ts:80](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L80)

#### Parameters

##### tpl

[`Template`](../wiki/Interface.Template)[]

##### scope?

`object` \| [`Context`](../wiki/Class.Context)

##### renderOptions?

[`RenderOptions`](../wiki/Interface.RenderOptions)

#### Returns

`Promise`\<`string`\>

***

### renderFile()

> **renderFile**(`file`, `ctx?`, `renderFileOptions?`): `Promise`\<`string`\>

Defined in: [liquid.ts:126](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L126)

#### Parameters

##### file

`string`

##### ctx?

`object` \| [`Context`](../wiki/Class.Context)

##### renderFileOptions?

[`RenderFileOptions`](../wiki/Interface.RenderFileOptions)

#### Returns

`Promise`\<`string`\>

***

### renderFileToStream()

> **renderFileToStream**(`file`, `scope?`, `options?`): `Promise`\<`ReadableStream`\<`string`\>\>

Defined in: [liquid.ts:197](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L197)

#### Parameters

##### file

`string`

##### scope?

`object` \| [`Context`](../wiki/Class.Context)

##### options?

[`RenderFileOptions`](../wiki/Interface.RenderFileOptions) = `{}`

#### Returns

`Promise`\<`ReadableStream`\<`string`\>\>

***

### renderToStream()

> **renderToStream**(`templates`, `scope?`, `options?`): `ReadableStream`\<`string`\>

Defined in: [liquid.ts:154](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L154)

#### Parameters

##### templates

[`Template`](../wiki/Interface.Template)[]

##### scope?

`object` \| [`Context`](../wiki/Class.Context)

##### options?

[`RenderOptions`](../wiki/Interface.RenderOptions) = `{}`

#### Returns

`ReadableStream`\<`string`\>

***

### unregisterFilter()

> **unregisterFilter**(`name`): `void`

Defined in: [liquid.ts:219](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L219)

#### Parameters

##### name

`string`

#### Returns

`void`

***

### unregisterTag()

> **unregisterTag**(`name`): `void`

Defined in: [liquid.ts:225](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L225)

#### Parameters

##### name

`string`

#### Returns

`void`

***

### variables()

> **variables**(`template`, `options?`): `Promise`\<`string`[]\>

Defined in: [liquid.ts:288](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L288)

Return an array of all variables without their properties.

#### Parameters

##### template

`string` \| [`Template`](../wiki/Interface.Template)[]

##### options?

[`StaticAnalysisOptions`](../wiki/Interface.StaticAnalysisOptions) = `{}`

#### Returns

`Promise`\<`string`[]\>

***

### variableSegments()

> **variableSegments**(`template`, `options?`): `Promise`\<[`SegmentArray`](../wiki/Internal.TypeAlias.SegmentArray)[]\>

Defined in: [liquid.ts:299](https://github.com/chr33s/liquid/blob/59cb31c1ed0581bca0861eaf89e7c923c6d4b477/src/liquid.ts#L299)

Return an array of all variables, each as an array of properties/segments.

#### Parameters

##### template

`string` \| [`Template`](../wiki/Interface.Template)[]

##### options?

[`StaticAnalysisOptions`](../wiki/Interface.StaticAnalysisOptions) = `{}`

#### Returns

`Promise`\<[`SegmentArray`](../wiki/Internal.TypeAlias.SegmentArray)[]\>
