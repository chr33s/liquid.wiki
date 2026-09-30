[@chr33s/liquid](../wiki/globals) / Tokenizer

# Class: Tokenizer

Defined in: [parser/tokenizer.ts:41](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L41)

## Constructors

### Constructor

> **new Tokenizer**(`input`, `operators?`, `file?`, `range?`): `Tokenizer`

Defined in: [parser/tokenizer.ts:48](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L48)

#### Parameters

##### input

`string`

##### operators?

[`Operators`](../wiki/TypeAlias.Operators) = `defaultOptions.operators`

##### file?

`string`

##### range?

\[`number`, `number`\]

#### Returns

`Tokenizer`

## Properties

### file?

> `optional` **file?**: `string`

Defined in: [parser/tokenizer.ts:51](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L51)

***

### input

> **input**: `string`

Defined in: [parser/tokenizer.ts:49](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L49)

***

### N

> **N**: `number`

Defined in: [parser/tokenizer.ts:43](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L43)

***

### p

> **p**: `number`

Defined in: [parser/tokenizer.ts:42](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L42)

## Methods

### advance()

> **advance**(`step?`): `void`

Defined in: [parser/tokenizer.ts:329](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L329)

#### Parameters

##### step?

`number` = `1`

#### Returns

`void`

***

### assert()

> **assert**(`pred`, `msg`, `pos?`): `void`

Defined in: [parser/tokenizer.ts:265](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L265)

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

Defined in: [parser/tokenizer.ts:333](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L333)

#### Returns

`boolean`

***

### error()

> **error**(`msg`, `pos?`): [`TokenizationError`](../wiki/Class.TokenizationError)

Defined in: [parser/tokenizer.ts:261](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L261)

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

Defined in: [parser/tokenizer.ts:471](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L471)

#### Parameters

##### word

`string`

#### Returns

`boolean`

***

### matchTrie()

> **matchTrie**\<`T`\>(`trie`): `number`

Defined in: [parser/tokenizer.ts:85](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L85)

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

Defined in: [parser/tokenizer.ts:489](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L489)

#### Parameters

##### n?

`number` = `0`

#### Returns

`string`

***

### peekType()

> **peekType**(`n?`): `number`

Defined in: [parser/tokenizer.ts:485](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L485)

#### Parameters

##### n?

`number` = `0`

#### Returns

`number`

***

### read()

> **read**(): `string`

Defined in: [parser/tokenizer.ts:336](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L336)

#### Returns

`string`

***

### readEndrawOrRawContent()

> **readEndrawOrRawContent**(`options`): [`TagToken`](../wiki/Class.TagToken) \| [`HTMLToken`](../wiki/Internal.Class.HTMLToken)

Defined in: [parser/tokenizer.ts:211](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L211)

#### Parameters

##### options

[`NormalizedFullOptions`](../wiki/Internal.Interface.NormalizedFullOptions)

#### Returns

[`TagToken`](../wiki/Class.TagToken) \| [`HTMLToken`](../wiki/Internal.Class.HTMLToken)

***

### readExpression()

> **readExpression**(): [`Expression`](../wiki/Class.Expression)

Defined in: [parser/tokenizer.ts:60](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L60)

#### Returns

[`Expression`](../wiki/Class.Expression)

***

### readExpressionTokens()

> **readExpressionTokens**(): `IterableIterator`\<[`Token`](../wiki/Class.Token)\>

Defined in: [parser/tokenizer.ts:64](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L64)

#### Returns

`IterableIterator`\<[`Token`](../wiki/Class.Token)\>

***

### readFileNameTemplate()

> **readFileNameTemplate**(`options`): `IterableIterator`\<[`TopLevelToken`](../wiki/TypeAlias.TopLevelToken)\>

Defined in: [parser/tokenizer.ts:461](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L461)

#### Parameters

##### options

[`NormalizedFullOptions`](../wiki/Internal.Interface.NormalizedFullOptions)

#### Returns

`IterableIterator`\<[`TopLevelToken`](../wiki/TypeAlias.TopLevelToken)\>

***

### readFilter()

> **readFilter**(): [`FilterToken`](../wiki/Internal.Class.FilterToken) \| `null`

Defined in: [parser/tokenizer.ts:110](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L110)

#### Returns

[`FilterToken`](../wiki/Internal.Class.FilterToken) \| `null`

***

### readFilterArg()

> **readFilterArg**(): [`FilterArg`](../wiki/Internal.TypeAlias.FilterArg) \| `undefined`

Defined in: [parser/tokenizer.ts:140](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L140)

#### Returns

[`FilterArg`](../wiki/Internal.TypeAlias.FilterArg) \| `undefined`

***

### readFilteredValue()

> **readFilteredValue**(): [`FilteredValueToken`](../wiki/Internal.Class.FilteredValueToken)

Defined in: [parser/tokenizer.ts:95](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L95)

#### Returns

[`FilteredValueToken`](../wiki/Internal.Class.FilteredValueToken)

***

### readFilters()

> **readFilters**(): [`FilterToken`](../wiki/Internal.Class.FilterToken)[]

Defined in: [parser/tokenizer.ts:102](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L102)

#### Returns

[`FilterToken`](../wiki/Internal.Class.FilterToken)[]

***

### readHash()

> **readHash**(`jekyllStyle?`): [`HashToken`](../wiki/Internal.Class.HashToken) \| `undefined`

Defined in: [parser/tokenizer.ts:308](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L308)

#### Parameters

##### jekyllStyle?

`string` \| `boolean`

#### Returns

[`HashToken`](../wiki/Internal.Class.HashToken) \| `undefined`

***

### readHashes()

> **readHashes**(`jekyllStyle?`): [`HashToken`](../wiki/Internal.Class.HashToken)[]

Defined in: [parser/tokenizer.ts:299](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L299)

#### Parameters

##### jekyllStyle?

`string` \| `boolean`

#### Returns

[`HashToken`](../wiki/Internal.Class.HashToken)[]

***

### readHTMLToken()

> **readHTMLToken**(`stopStrings`): [`HTMLToken`](../wiki/Internal.Class.HTMLToken)

Defined in: [parser/tokenizer.ts:168](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L168)

#### Parameters

##### stopStrings

`string`[]

#### Returns

[`HTMLToken`](../wiki/Internal.Class.HTMLToken)

***

### readIdentifier()

> **readIdentifier**(): [`IdentifierToken`](../wiki/Internal.Class.IdentifierToken)

Defined in: [parser/tokenizer.ts:280](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L280)

#### Returns

[`IdentifierToken`](../wiki/Internal.Class.IdentifierToken)

***

### readLiquidTagToken()

> **readLiquidTagToken**(`options`): [`LiquidTagToken`](../wiki/Internal.Class.LiquidTagToken) \| `undefined`

Defined in: [parser/tokenizer.ts:251](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L251)

#### Parameters

##### options

[`NormalizedFullOptions`](../wiki/Internal.Interface.NormalizedFullOptions)

#### Returns

[`LiquidTagToken`](../wiki/Internal.Class.LiquidTagToken) \| `undefined`

***

### readLiquidTagTokens()

> **readLiquidTagTokens**(`options?`): [`LiquidTagToken`](../wiki/Internal.Class.LiquidTagToken)[]

Defined in: [parser/tokenizer.ts:242](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L242)

#### Parameters

##### options?

[`NormalizedFullOptions`](../wiki/Internal.Interface.NormalizedFullOptions) = `defaultOptions`

#### Returns

[`LiquidTagToken`](../wiki/Internal.Class.LiquidTagToken)[]

***

### readLiteral()

> **readLiteral**(): [`LiteralToken`](../wiki/Interface.LiteralToken) \| `undefined`

Defined in: [parser/tokenizer.ts:417](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L417)

#### Returns

[`LiteralToken`](../wiki/Interface.LiteralToken) \| `undefined`

***

### readNonEmptyIdentifier()

> **readNonEmptyIdentifier**(): [`IdentifierToken`](../wiki/Internal.Class.IdentifierToken) \| `undefined`

Defined in: [parser/tokenizer.ts:287](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L287)

#### Returns

[`IdentifierToken`](../wiki/Internal.Class.IdentifierToken) \| `undefined`

***

### readNumber()

> **readNumber**(): [`NumberToken`](../wiki/Interface.NumberToken) \| `undefined`

Defined in: [parser/tokenizer.ts:394](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L394)

#### Returns

[`NumberToken`](../wiki/Interface.NumberToken) \| `undefined`

***

### readOperator()

> **readOperator**(): [`OperatorToken`](../wiki/Internal.Class.OperatorToken) \| `undefined`

Defined in: [parser/tokenizer.ts:79](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L79)

#### Returns

[`OperatorToken`](../wiki/Internal.Class.OperatorToken) \| `undefined`

***

### readOutputToken()

> **readOutputToken**(`options?`): [`OutputToken`](../wiki/Internal.Class.OutputToken)

Defined in: [parser/tokenizer.ts:201](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L201)

#### Parameters

##### options?

[`NormalizedFullOptions`](../wiki/Internal.Interface.NormalizedFullOptions) = `defaultOptions`

#### Returns

[`OutputToken`](../wiki/Internal.Class.OutputToken)

***

### readQuoted()

> **readQuoted**(): [`QuotedToken`](../wiki/Interface.QuotedToken) \| `undefined`

Defined in: [parser/tokenizer.ts:446](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L446)

#### Returns

[`QuotedToken`](../wiki/Interface.QuotedToken) \| `undefined`

***

### readRange()

> **readRange**(): [`RangeToken`](../wiki/Interface.RangeToken) \| `undefined`

Defined in: [parser/tokenizer.ts:426](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L426)

#### Returns

[`RangeToken`](../wiki/Interface.RangeToken) \| `undefined`

***

### readScopeValue()

> **readScopeValue**(): [`ValueToken`](../wiki/TypeAlias.ValueToken) \| `undefined`

Defined in: [parser/tokenizer.ts:356](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L356)

#### Returns

[`ValueToken`](../wiki/TypeAlias.ValueToken) \| `undefined`

***

### readTagName()

> **readTagName**(): `string`

Defined in: [parser/tokenizer.ts:292](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L292)

#### Returns

`string`

***

### readTagToken()

> **readTagToken**(`options`): [`TagToken`](../wiki/Class.TagToken)

Defined in: [parser/tokenizer.ts:177](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L177)

#### Parameters

##### options

[`NormalizedFullOptions`](../wiki/Internal.Interface.NormalizedFullOptions)

#### Returns

[`TagToken`](../wiki/Class.TagToken)

***

### readTo()

> **readTo**(`end`): `number`

Defined in: [parser/tokenizer.ts:339](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L339)

#### Parameters

##### end

`string`

#### Returns

`number`

***

### readToDelimiter()

> **readToDelimiter**(`delimiter`, `respectQuoted?`): `number`

Defined in: [parser/tokenizer.ts:188](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L188)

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

Defined in: [parser/tokenizer.ts:160](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L160)

#### Parameters

##### options

[`NormalizedFullOptions`](../wiki/Internal.Interface.NormalizedFullOptions)

#### Returns

[`TopLevelToken`](../wiki/TypeAlias.TopLevelToken)

***

### readTopLevelTokens()

> **readTopLevelTokens**(`options?`): [`TopLevelToken`](../wiki/TypeAlias.TopLevelToken)[]

Defined in: [parser/tokenizer.ts:150](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L150)

#### Parameters

##### options?

[`NormalizedFullOptions`](../wiki/Internal.Interface.NormalizedFullOptions) = `defaultOptions`

#### Returns

[`TopLevelToken`](../wiki/TypeAlias.TopLevelToken)[]

***

### readValue()

> **readValue**(): [`ValueToken`](../wiki/TypeAlias.ValueToken) \| `undefined`

Defined in: [parser/tokenizer.ts:347](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L347)

#### Returns

[`ValueToken`](../wiki/TypeAlias.ValueToken) \| `undefined`

***

### readValueOrThrow()

> **readValueOrThrow**(): [`ValueToken`](../wiki/TypeAlias.ValueToken)

Defined in: [parser/tokenizer.ts:440](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L440)

#### Returns

[`ValueToken`](../wiki/TypeAlias.ValueToken)

***

### ~~readWord()~~

> **readWord**(): [`IdentifierToken`](../wiki/Internal.Class.IdentifierToken)

Defined in: [parser/tokenizer.ts:276](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L276)

#### Returns

[`IdentifierToken`](../wiki/Internal.Class.IdentifierToken)

#### Deprecated

use #readIdentifier instead

***

### remaining()

> **remaining**(): `string`

Defined in: [parser/tokenizer.ts:325](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L325)

#### Returns

`string`

***

### rmatch()

> **rmatch**(`pattern`): `boolean`

Defined in: [parser/tokenizer.ts:478](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L478)

#### Parameters

##### pattern

`string`

#### Returns

`boolean`

***

### skipBlank()

> **skipBlank**(): `void`

Defined in: [parser/tokenizer.ts:493](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L493)

#### Returns

`void`

***

### snapshot()

> **snapshot**(`begin?`): `string`

Defined in: [parser/tokenizer.ts:269](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/parser/tokenizer.ts#L269)

#### Parameters

##### begin?

`number` = `...`

#### Returns

`string`
