[@chr33s/liquid](../wiki/globals) / Parser

# Class: Parser

Defined in: [parser/parser.ts:12](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/parser.ts#L12)

## Constructors

### Constructor

> **new Parser**(`liquid`): `Parser`

Defined in: [parser/parser.ts:18](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/parser.ts#L18)

#### Parameters

##### liquid

[`Liquid`](../wiki/Class.Liquid)

#### Returns

`Parser`

## Methods

### parse()

> **parse**(`html`, `filepath?`): [`Template`](../wiki/Interface.Template)[]

Defined in: [parser/parser.ts:25](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/parser.ts#L25)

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

Defined in: [parser/parser.ts:70](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/parser.ts#L70)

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

Defined in: [parser/parser.ts:66](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/parser.ts#L66)

#### Parameters

##### tokens

[`TopLevelToken`](../wiki/TypeAlias.TopLevelToken)[]

#### Returns

[`ParseStream`](../wiki/Class.ParseStream)\<[`TopLevelToken`](../wiki/TypeAlias.TopLevelToken)\>

***

### parseToken()

> **parseToken**(`token`, `remainTokens`): [`Tag`](../wiki/Class.Tag) \| [`Output`](../wiki/Class.Output) \| [`HTML`](../wiki/Internal.Class.HTML)

Defined in: [parser/parser.ts:49](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/parser.ts#L49)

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

Defined in: [parser/parser.ts:33](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/parser.ts#L33)

#### Parameters

##### tokens

[`TopLevelToken`](../wiki/TypeAlias.TopLevelToken)[]

#### Returns

[`Template`](../wiki/Interface.Template)[]
