[@chr33s/liquid](../wiki/globals) / Parser

# Class: Parser

Defined in: [parser/parser.ts:12](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/parser.ts#L12)

## Constructors

### Constructor

> **new Parser**(`liquid`): `Parser`

Defined in: [parser/parser.ts:19](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/parser.ts#L19)

#### Parameters

##### liquid

[`Liquid`](../wiki/Class.Liquid)

#### Returns

`Parser`

## Methods

### parse()

> **parse**(`html`, `filepath?`): [`Template`](../wiki/Interface.Template)[]

Defined in: [parser/parser.ts:27](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/parser.ts#L27)

#### Parameters

##### html

`string`

##### filepath?

`string`

#### Returns

[`Template`](../wiki/Interface.Template)[]

***

### parseFile()

> **parseFile**(`file`, `type?`, `currentFile?`, `options?`): `Generator`\<`unknown`, [`Template`](../wiki/Interface.Template)[], [`Template`](../wiki/Interface.Template)[]\>

Defined in: [parser/parser.ts:85](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/parser.ts#L85)

#### Parameters

##### file

`string`

##### type?

[`LookupType`](../wiki/Enumeration.LookupType) = `LookupType.Root`

##### currentFile?

`string`

##### options?

[`OperationOptions`](../wiki/Interface.OperationOptions) = `{}`

#### Returns

`Generator`\<`unknown`, [`Template`](../wiki/Interface.Template)[], [`Template`](../wiki/Interface.Template)[]\>

***

### parseStream()

> **parseStream**(`tokens`): [`ParseStream`](../wiki/Class.ParseStream)\<[`TopLevelToken`](../wiki/TypeAlias.TopLevelToken)\>

Defined in: [parser/parser.ts:81](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/parser.ts#L81)

#### Parameters

##### tokens

[`TopLevelToken`](../wiki/TypeAlias.TopLevelToken)[]

#### Returns

[`ParseStream`](../wiki/Class.ParseStream)\<[`TopLevelToken`](../wiki/TypeAlias.TopLevelToken)\>

***

### parseToken()

> **parseToken**(`token`, `remainTokens`): [`Tag`](../wiki/Class.Tag) \| [`Output`](../wiki/Class.Output) \| [`HTML`](../wiki/Internal.Class.HTML)

Defined in: [parser/parser.ts:58](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/parser.ts#L58)

#### Parameters

##### token

[`TopLevelToken`](../wiki/TypeAlias.TopLevelToken)

##### remainTokens

[`TopLevelToken`](../wiki/TypeAlias.TopLevelToken)[]

#### Returns

[`Tag`](../wiki/Class.Tag) \| [`Output`](../wiki/Class.Output) \| [`HTML`](../wiki/Internal.Class.HTML)

***

### parseTokens()

> **parseTokens**(`tokens`): [`Template`](../wiki/Interface.Template)[]

Defined in: [parser/parser.ts:42](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/parser.ts#L42)

#### Parameters

##### tokens

[`TopLevelToken`](../wiki/TypeAlias.TopLevelToken)[]

#### Returns

[`Template`](../wiki/Interface.Template)[]
