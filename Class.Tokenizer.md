[@chr33s/liquid](../wiki/globals) / Tokenizer

# Class: Tokenizer

Defined in: [parser/tokenizer.ts:41](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L41)

## Constructors

### Constructor

> **new Tokenizer**(`input`, `operators?`, `file?`, `range?`, `groupedExpressions?`): `Tokenizer`

Defined in: [parser/tokenizer.ts:49](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L49)

#### Parameters

##### input

`string`

##### operators?

[`Operators`](../wiki/TypeAlias.Operators) = `defaultOptions.operators`

##### file?

`string`

##### range?

\[`number`, `number`\]

##### groupedExpressions?

`boolean` = `false`

#### Returns

`Tokenizer`

## Properties

### file?

> `optional` **file?**: `string`

Defined in: [parser/tokenizer.ts:52](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L52)

***

### groupedExpressions

> **groupedExpressions**: `boolean`

Defined in: [parser/tokenizer.ts:44](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L44)

***

### input

> **input**: `string`

Defined in: [parser/tokenizer.ts:50](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L50)

***

### N

> **N**: `number`

Defined in: [parser/tokenizer.ts:43](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L43)

***

### p

> **p**: `number`

Defined in: [parser/tokenizer.ts:42](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L42)

## Methods

### advance()

> **advance**(`step?`): `void`

Defined in: [parser/tokenizer.ts:335](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L335)

#### Parameters

##### step?

`number` = `1`

#### Returns

`void`

***

### assert()

> **assert**(`pred`, `msg`, `pos?`): `void`

Defined in: [parser/tokenizer.ts:271](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L271)

#### Parameters

##### pred

`unknown`

##### msg

`string` \| (() => `string`)

##### pos?

`number`

#### Returns

`void`

***

### end()

> **end**(): `boolean`

Defined in: [parser/tokenizer.ts:339](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L339)

#### Returns

`boolean`

***

### error()

> **error**(`msg`, `pos?`): [`TokenizationError`](../wiki/Class.TokenizationError)

Defined in: [parser/tokenizer.ts:267](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L267)

#### Parameters

##### msg

`string`

##### pos?

`number` = `...`

#### Returns

[`TokenizationError`](../wiki/Class.TokenizationError)

***

### match()

> **match**(`word`): `boolean`

Defined in: [parser/tokenizer.ts:491](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L491)

#### Parameters

##### word

`string`

#### Returns

`boolean`

***

### matchTrie()

> **matchTrie**\<`T`\>(`trie`): `number`

Defined in: [parser/tokenizer.ts:88](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L88)

#### Type Parameters

##### T

`T`

#### Parameters

##### trie

[`Trie`](../wiki/TypeAlias.Trie)\<`T`\>

#### Returns

`number`

***

### peek()

> **peek**(`n?`): `string`

Defined in: [parser/tokenizer.ts:509](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L509)

#### Parameters

##### n?

`number` = `0`

#### Returns

`string`

***

### peekType()

> **peekType**(`n?`): `number`

Defined in: [parser/tokenizer.ts:505](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L505)

#### Parameters

##### n?

`number` = `0`

#### Returns

`number`

***

### read()

> **read**(): `string`

Defined in: [parser/tokenizer.ts:342](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L342)

#### Returns

`string`

***

### readEndrawOrRawContent()

> **readEndrawOrRawContent**(`options`): [`TagToken`](../wiki/Class.TagToken) \| [`HTMLToken`](../wiki/Internal.Class.HTMLToken)

Defined in: [parser/tokenizer.ts:217](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L217)

#### Parameters

##### options

[`NormalizedFullOptions`](../wiki/Internal.Interface.NormalizedFullOptions)

#### Returns

[`TagToken`](../wiki/Class.TagToken) \| [`HTMLToken`](../wiki/Internal.Class.HTMLToken)

***

### readExpression()

> **readExpression**(): [`Expression`](../wiki/Class.Expression)

Defined in: [parser/tokenizer.ts:63](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L63)

#### Returns

[`Expression`](../wiki/Class.Expression)

***

### readExpressionTokens()

> **readExpressionTokens**(): `IterableIterator`\<[`Token`](../wiki/Class.Token)\>

Defined in: [parser/tokenizer.ts:67](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L67)

#### Returns

`IterableIterator`\<[`Token`](../wiki/Class.Token)\>

***

### readFileNameTemplate()

> **readFileNameTemplate**(`options`): `IterableIterator`\<[`TopLevelToken`](../wiki/TypeAlias.TopLevelToken)\>

Defined in: [parser/tokenizer.ts:481](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L481)

#### Parameters

##### options

[`NormalizedFullOptions`](../wiki/Internal.Interface.NormalizedFullOptions)

#### Returns

`IterableIterator`\<[`TopLevelToken`](../wiki/TypeAlias.TopLevelToken)\>

***

### readFilter()

> **readFilter**(): [`FilterToken`](../wiki/Internal.Class.FilterToken) \| `null`

Defined in: [parser/tokenizer.ts:116](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L116)

#### Returns

[`FilterToken`](../wiki/Internal.Class.FilterToken) \| `null`

***

### readFilterArg()

> **readFilterArg**(): [`FilterArg`](../wiki/Internal.TypeAlias.FilterArg) \| `undefined`

Defined in: [parser/tokenizer.ts:146](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L146)

#### Returns

[`FilterArg`](../wiki/Internal.TypeAlias.FilterArg) \| `undefined`

***

### readFilteredValue()

> **readFilteredValue**(): [`FilteredValueToken`](../wiki/Interface.FilteredValueToken)

Defined in: [parser/tokenizer.ts:98](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L98)

#### Returns

[`FilteredValueToken`](../wiki/Interface.FilteredValueToken)

***

### readFilters()

> **readFilters**(): [`FilterToken`](../wiki/Internal.Class.FilterToken)[]

Defined in: [parser/tokenizer.ts:105](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L105)

#### Returns

[`FilterToken`](../wiki/Internal.Class.FilterToken)[]

***

### readGroupOrRange()

> **readGroupOrRange**(): [`RangeToken`](../wiki/Interface.RangeToken) \| [`FilteredValueToken`](../wiki/Interface.FilteredValueToken) \| `undefined`

Defined in: [parser/tokenizer.ts:432](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L432)

#### Returns

[`RangeToken`](../wiki/Interface.RangeToken) \| [`FilteredValueToken`](../wiki/Interface.FilteredValueToken) \| `undefined`

***

### readHash()

> **readHash**(`jekyllStyle?`): [`HashToken`](../wiki/Internal.Class.HashToken) \| `undefined`

Defined in: [parser/tokenizer.ts:314](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L314)

#### Parameters

##### jekyllStyle?

`string` \| `boolean`

#### Returns

[`HashToken`](../wiki/Internal.Class.HashToken) \| `undefined`

***

### readHashes()

> **readHashes**(`jekyllStyle?`): [`HashToken`](../wiki/Internal.Class.HashToken)[]

Defined in: [parser/tokenizer.ts:305](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L305)

#### Parameters

##### jekyllStyle?

`string` \| `boolean`

#### Returns

[`HashToken`](../wiki/Internal.Class.HashToken)[]

***

### readHTMLToken()

> **readHTMLToken**(`stopStrings`): [`HTMLToken`](../wiki/Internal.Class.HTMLToken)

Defined in: [parser/tokenizer.ts:174](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L174)

#### Parameters

##### stopStrings

`string`[]

#### Returns

[`HTMLToken`](../wiki/Internal.Class.HTMLToken)

***

### readIdentifier()

> **readIdentifier**(): [`IdentifierToken`](../wiki/Internal.Class.IdentifierToken)

Defined in: [parser/tokenizer.ts:286](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L286)

#### Returns

[`IdentifierToken`](../wiki/Internal.Class.IdentifierToken)

***

### readLiquidTagToken()

> **readLiquidTagToken**(`options`): [`LiquidTagToken`](../wiki/Internal.Class.LiquidTagToken) \| `undefined`

Defined in: [parser/tokenizer.ts:257](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L257)

#### Parameters

##### options

[`NormalizedFullOptions`](../wiki/Internal.Interface.NormalizedFullOptions)

#### Returns

[`LiquidTagToken`](../wiki/Internal.Class.LiquidTagToken) \| `undefined`

***

### readLiquidTagTokens()

> **readLiquidTagTokens**(`options?`): [`LiquidTagToken`](../wiki/Internal.Class.LiquidTagToken)[]

Defined in: [parser/tokenizer.ts:248](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L248)

#### Parameters

##### options?

[`NormalizedFullOptions`](../wiki/Internal.Interface.NormalizedFullOptions) = `defaultOptions`

#### Returns

[`LiquidTagToken`](../wiki/Internal.Class.LiquidTagToken)[]

***

### readLiteral()

> **readLiteral**(): [`LiteralToken`](../wiki/Interface.LiteralToken) \| `undefined`

Defined in: [parser/tokenizer.ts:423](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L423)

#### Returns

[`LiteralToken`](../wiki/Interface.LiteralToken) \| `undefined`

***

### readNonEmptyIdentifier()

> **readNonEmptyIdentifier**(): [`IdentifierToken`](../wiki/Internal.Class.IdentifierToken) \| `undefined`

Defined in: [parser/tokenizer.ts:293](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L293)

#### Returns

[`IdentifierToken`](../wiki/Internal.Class.IdentifierToken) \| `undefined`

***

### readNumber()

> **readNumber**(): [`NumberToken`](../wiki/Interface.NumberToken) \| `undefined`

Defined in: [parser/tokenizer.ts:400](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L400)

#### Returns

[`NumberToken`](../wiki/Interface.NumberToken) \| `undefined`

***

### readOperator()

> **readOperator**(): [`OperatorToken`](../wiki/Internal.Class.OperatorToken) \| `undefined`

Defined in: [parser/tokenizer.ts:82](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L82)

#### Returns

[`OperatorToken`](../wiki/Internal.Class.OperatorToken) \| `undefined`

***

### readOutputToken()

> **readOutputToken**(`options?`): [`OutputToken`](../wiki/Internal.Class.OutputToken)

Defined in: [parser/tokenizer.ts:207](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L207)

#### Parameters

##### options?

[`NormalizedFullOptions`](../wiki/Internal.Interface.NormalizedFullOptions) = `defaultOptions`

#### Returns

[`OutputToken`](../wiki/Internal.Class.OutputToken)

***

### readQuoted()

> **readQuoted**(): [`QuotedToken`](../wiki/Interface.QuotedToken) \| `undefined`

Defined in: [parser/tokenizer.ts:466](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L466)

#### Returns

[`QuotedToken`](../wiki/Interface.QuotedToken) \| `undefined`

***

### readScopeValue()

> **readScopeValue**(): [`ValueToken`](../wiki/TypeAlias.ValueToken) \| `undefined`

Defined in: [parser/tokenizer.ts:362](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L362)

#### Returns

[`ValueToken`](../wiki/TypeAlias.ValueToken) \| `undefined`

***

### readTagName()

> **readTagName**(): `string`

Defined in: [parser/tokenizer.ts:298](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L298)

#### Returns

`string`

***

### readTagToken()

> **readTagToken**(`options`): [`TagToken`](../wiki/Class.TagToken)

Defined in: [parser/tokenizer.ts:183](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L183)

#### Parameters

##### options

[`NormalizedFullOptions`](../wiki/Internal.Interface.NormalizedFullOptions)

#### Returns

[`TagToken`](../wiki/Class.TagToken)

***

### readTo()

> **readTo**(`end`): `number`

Defined in: [parser/tokenizer.ts:345](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L345)

#### Parameters

##### end

`string`

#### Returns

`number`

***

### readToDelimiter()

> **readToDelimiter**(`delimiter`, `respectQuoted?`): `number`

Defined in: [parser/tokenizer.ts:194](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L194)

#### Parameters

##### delimiter

`string`

##### respectQuoted?

`boolean` = `false`

#### Returns

`number`

***

### readTopLevelToken()

> **readTopLevelToken**(`options`): [`TopLevelToken`](../wiki/TypeAlias.TopLevelToken)

Defined in: [parser/tokenizer.ts:166](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L166)

#### Parameters

##### options

[`NormalizedFullOptions`](../wiki/Internal.Interface.NormalizedFullOptions)

#### Returns

[`TopLevelToken`](../wiki/TypeAlias.TopLevelToken)

***

### readTopLevelTokens()

> **readTopLevelTokens**(`options?`): [`TopLevelToken`](../wiki/TypeAlias.TopLevelToken)[]

Defined in: [parser/tokenizer.ts:156](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L156)

#### Parameters

##### options?

[`NormalizedFullOptions`](../wiki/Internal.Interface.NormalizedFullOptions) = `defaultOptions`

#### Returns

[`TopLevelToken`](../wiki/TypeAlias.TopLevelToken)[]

***

### readValue()

> **readValue**(): [`ValueToken`](../wiki/TypeAlias.ValueToken) \| `undefined`

Defined in: [parser/tokenizer.ts:353](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L353)

#### Returns

[`ValueToken`](../wiki/TypeAlias.ValueToken) \| `undefined`

***

### readValueOrThrow()

> **readValueOrThrow**(): [`ValueToken`](../wiki/TypeAlias.ValueToken)

Defined in: [parser/tokenizer.ts:460](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L460)

#### Returns

[`ValueToken`](../wiki/TypeAlias.ValueToken)

***

### ~~readWord()~~

> **readWord**(): [`IdentifierToken`](../wiki/Internal.Class.IdentifierToken)

Defined in: [parser/tokenizer.ts:282](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L282)

#### Returns

[`IdentifierToken`](../wiki/Internal.Class.IdentifierToken)

#### Deprecated

use #readIdentifier instead

***

### remaining()

> **remaining**(): `string`

Defined in: [parser/tokenizer.ts:331](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L331)

#### Returns

`string`

***

### rmatch()

> **rmatch**(`pattern`): `boolean`

Defined in: [parser/tokenizer.ts:498](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L498)

#### Parameters

##### pattern

`string`

#### Returns

`boolean`

***

### skipBlank()

> **skipBlank**(): `void`

Defined in: [parser/tokenizer.ts:513](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L513)

#### Returns

`void`

***

### snapshot()

> **snapshot**(`begin?`): `string`

Defined in: [parser/tokenizer.ts:275](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/parser/tokenizer.ts#L275)

#### Parameters

##### begin?

`number` = `...`

#### Returns

`string`
