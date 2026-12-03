[@chr33s/liquid](../wiki/globals) / Tokenizer

# Class: Tokenizer

Defined in: [parser/tokenizer.ts:42](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L42)

## Constructors

### Constructor

> **new Tokenizer**(`input`, `operators?`, `file?`, `range?`, `groupedExpressions?`, `nestingLimit?`): `Tokenizer`

Defined in: [parser/tokenizer.ts:51](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L51)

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

##### nestingLimit?

`number` = `defaultOptions.nestingLimit`

#### Returns

`Tokenizer`

## Properties

### file?

> `optional` **file?**: `string`

Defined in: [parser/tokenizer.ts:54](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L54)

***

### groupedExpressions

> **groupedExpressions**: `boolean`

Defined in: [parser/tokenizer.ts:45](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L45)

***

### input

> **input**: `string`

Defined in: [parser/tokenizer.ts:52](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L52)

***

### N

> **N**: `number`

Defined in: [parser/tokenizer.ts:44](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L44)

***

### p

> **p**: `number`

Defined in: [parser/tokenizer.ts:43](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L43)

## Methods

### advance()

> **advance**(`step?`): `void`

Defined in: [parser/tokenizer.ts:339](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L339)

#### Parameters

##### step?

`number` = `1`

#### Returns

`void`

***

### assert()

> **assert**(`pred`, `msg`, `pos?`): `void`

Defined in: [parser/tokenizer.ts:275](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L275)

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

Defined in: [parser/tokenizer.ts:343](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L343)

#### Returns

`boolean`

***

### error()

> **error**(`msg`, `pos?`): [`TokenizationError`](../wiki/Class.TokenizationError)

Defined in: [parser/tokenizer.ts:271](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L271)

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

Defined in: [parser/tokenizer.ts:504](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L504)

#### Parameters

##### word

`string`

#### Returns

`boolean`

***

### matchTrie()

> **matchTrie**\<`T`\>(`trie`): `number`

Defined in: [parser/tokenizer.ts:92](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L92)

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

Defined in: [parser/tokenizer.ts:522](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L522)

#### Parameters

##### n?

`number` = `0`

#### Returns

`string`

***

### peekType()

> **peekType**(`n?`): `number`

Defined in: [parser/tokenizer.ts:518](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L518)

#### Parameters

##### n?

`number` = `0`

#### Returns

`number`

***

### read()

> **read**(): `string`

Defined in: [parser/tokenizer.ts:346](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L346)

#### Returns

`string`

***

### readEndrawOrRawContent()

> **readEndrawOrRawContent**(`options`): [`TagToken`](../wiki/Class.TagToken) \| [`HTMLToken`](../wiki/Internal.Class.HTMLToken)

Defined in: [parser/tokenizer.ts:221](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L221)

#### Parameters

##### options

[`NormalizedFullOptions`](../wiki/Internal.Interface.NormalizedFullOptions)

#### Returns

[`TagToken`](../wiki/Class.TagToken) \| [`HTMLToken`](../wiki/Internal.Class.HTMLToken)

***

### readExpression()

> **readExpression**(): [`Expression`](../wiki/Class.Expression)

Defined in: [parser/tokenizer.ts:67](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L67)

#### Returns

[`Expression`](../wiki/Class.Expression)

***

### readExpressionTokens()

> **readExpressionTokens**(): `IterableIterator`\<[`Token`](../wiki/Class.Token)\>

Defined in: [parser/tokenizer.ts:71](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L71)

#### Returns

`IterableIterator`\<[`Token`](../wiki/Class.Token)\>

***

### readFileNameTemplate()

> **readFileNameTemplate**(`options`): `IterableIterator`\<[`TopLevelToken`](../wiki/TypeAlias.TopLevelToken)\>

Defined in: [parser/tokenizer.ts:494](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L494)

#### Parameters

##### options

[`NormalizedFullOptions`](../wiki/Internal.Interface.NormalizedFullOptions)

#### Returns

`IterableIterator`\<[`TopLevelToken`](../wiki/TypeAlias.TopLevelToken)\>

***

### readFilter()

> **readFilter**(): [`FilterToken`](../wiki/Interface.FilterToken) \| `null`

Defined in: [parser/tokenizer.ts:120](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L120)

#### Returns

[`FilterToken`](../wiki/Interface.FilterToken) \| `null`

***

### readFilterArg()

> **readFilterArg**(): [`FilterArg`](../wiki/Internal.TypeAlias.FilterArg) \| `undefined`

Defined in: [parser/tokenizer.ts:150](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L150)

#### Returns

[`FilterArg`](../wiki/Internal.TypeAlias.FilterArg) \| `undefined`

***

### readFilteredValue()

> **readFilteredValue**(): [`FilteredValueToken`](../wiki/Interface.FilteredValueToken)

Defined in: [parser/tokenizer.ts:102](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L102)

#### Returns

[`FilteredValueToken`](../wiki/Interface.FilteredValueToken)

***

### readFilters()

> **readFilters**(): [`FilterToken`](../wiki/Interface.FilterToken)[]

Defined in: [parser/tokenizer.ts:109](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L109)

#### Returns

[`FilterToken`](../wiki/Interface.FilterToken)[]

***

### readGroupOrRange()

> **readGroupOrRange**(): [`RangeToken`](../wiki/Interface.RangeToken) \| [`FilteredValueToken`](../wiki/Interface.FilteredValueToken) \| `undefined`

Defined in: [parser/tokenizer.ts:436](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L436)

#### Returns

[`RangeToken`](../wiki/Interface.RangeToken) \| [`FilteredValueToken`](../wiki/Interface.FilteredValueToken) \| `undefined`

***

### readHash()

> **readHash**(`jekyllStyle?`): [`HashToken`](../wiki/Internal.Class.HashToken) \| `undefined`

Defined in: [parser/tokenizer.ts:318](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L318)

#### Parameters

##### jekyllStyle?

`string` \| `boolean`

#### Returns

[`HashToken`](../wiki/Internal.Class.HashToken) \| `undefined`

***

### readHashes()

> **readHashes**(`jekyllStyle?`): [`HashToken`](../wiki/Internal.Class.HashToken)[]

Defined in: [parser/tokenizer.ts:309](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L309)

#### Parameters

##### jekyllStyle?

`string` \| `boolean`

#### Returns

[`HashToken`](../wiki/Internal.Class.HashToken)[]

***

### readHTMLToken()

> **readHTMLToken**(`stopStrings`): [`HTMLToken`](../wiki/Internal.Class.HTMLToken)

Defined in: [parser/tokenizer.ts:178](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L178)

#### Parameters

##### stopStrings

`string`[]

#### Returns

[`HTMLToken`](../wiki/Internal.Class.HTMLToken)

***

### readIdentifier()

> **readIdentifier**(): [`IdentifierToken`](../wiki/Internal.Class.IdentifierToken)

Defined in: [parser/tokenizer.ts:290](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L290)

#### Returns

[`IdentifierToken`](../wiki/Internal.Class.IdentifierToken)

***

### readLiquidTagToken()

> **readLiquidTagToken**(`options`): [`LiquidTagToken`](../wiki/Internal.Class.LiquidTagToken) \| `undefined`

Defined in: [parser/tokenizer.ts:261](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L261)

#### Parameters

##### options

[`NormalizedFullOptions`](../wiki/Internal.Interface.NormalizedFullOptions)

#### Returns

[`LiquidTagToken`](../wiki/Internal.Class.LiquidTagToken) \| `undefined`

***

### readLiquidTagTokens()

> **readLiquidTagTokens**(`options?`): [`LiquidTagToken`](../wiki/Internal.Class.LiquidTagToken)[]

Defined in: [parser/tokenizer.ts:252](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L252)

#### Parameters

##### options?

[`NormalizedFullOptions`](../wiki/Internal.Interface.NormalizedFullOptions) = `defaultOptions`

#### Returns

[`LiquidTagToken`](../wiki/Internal.Class.LiquidTagToken)[]

***

### readLiteral()

> **readLiteral**(): [`LiteralToken`](../wiki/Interface.LiteralToken) \| `undefined`

Defined in: [parser/tokenizer.ts:427](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L427)

#### Returns

[`LiteralToken`](../wiki/Interface.LiteralToken) \| `undefined`

***

### readNonEmptyIdentifier()

> **readNonEmptyIdentifier**(): [`IdentifierToken`](../wiki/Internal.Class.IdentifierToken) \| `undefined`

Defined in: [parser/tokenizer.ts:297](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L297)

#### Returns

[`IdentifierToken`](../wiki/Internal.Class.IdentifierToken) \| `undefined`

***

### readNumber()

> **readNumber**(): [`NumberToken`](../wiki/Interface.NumberToken) \| `undefined`

Defined in: [parser/tokenizer.ts:404](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L404)

#### Returns

[`NumberToken`](../wiki/Interface.NumberToken) \| `undefined`

***

### readOperator()

> **readOperator**(): [`OperatorToken`](../wiki/Internal.Class.OperatorToken) \| `undefined`

Defined in: [parser/tokenizer.ts:86](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L86)

#### Returns

[`OperatorToken`](../wiki/Internal.Class.OperatorToken) \| `undefined`

***

### readOutputToken()

> **readOutputToken**(`options?`): [`OutputToken`](../wiki/Internal.Class.OutputToken)

Defined in: [parser/tokenizer.ts:211](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L211)

#### Parameters

##### options?

[`NormalizedFullOptions`](../wiki/Internal.Interface.NormalizedFullOptions) = `defaultOptions`

#### Returns

[`OutputToken`](../wiki/Internal.Class.OutputToken)

***

### readQuoted()

> **readQuoted**(): [`QuotedToken`](../wiki/Interface.QuotedToken) \| `undefined`

Defined in: [parser/tokenizer.ts:479](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L479)

#### Returns

[`QuotedToken`](../wiki/Interface.QuotedToken) \| `undefined`

***

### readScopeValue()

> **readScopeValue**(): [`ValueToken`](../wiki/TypeAlias.ValueToken) \| `undefined`

Defined in: [parser/tokenizer.ts:366](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L366)

#### Returns

[`ValueToken`](../wiki/TypeAlias.ValueToken) \| `undefined`

***

### readTagName()

> **readTagName**(): `string`

Defined in: [parser/tokenizer.ts:302](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L302)

#### Returns

`string`

***

### readTagToken()

> **readTagToken**(`options`): [`TagToken`](../wiki/Class.TagToken)

Defined in: [parser/tokenizer.ts:187](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L187)

#### Parameters

##### options

[`NormalizedFullOptions`](../wiki/Internal.Interface.NormalizedFullOptions)

#### Returns

[`TagToken`](../wiki/Class.TagToken)

***

### readTo()

> **readTo**(`end`): `number`

Defined in: [parser/tokenizer.ts:349](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L349)

#### Parameters

##### end

`string`

#### Returns

`number`

***

### readToDelimiter()

> **readToDelimiter**(`delimiter`, `respectQuoted?`): `number`

Defined in: [parser/tokenizer.ts:198](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L198)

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

Defined in: [parser/tokenizer.ts:170](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L170)

#### Parameters

##### options

[`NormalizedFullOptions`](../wiki/Internal.Interface.NormalizedFullOptions)

#### Returns

[`TopLevelToken`](../wiki/TypeAlias.TopLevelToken)

***

### readTopLevelTokens()

> **readTopLevelTokens**(`options?`): [`TopLevelToken`](../wiki/TypeAlias.TopLevelToken)[]

Defined in: [parser/tokenizer.ts:160](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L160)

#### Parameters

##### options?

[`NormalizedFullOptions`](../wiki/Internal.Interface.NormalizedFullOptions) = `defaultOptions`

#### Returns

[`TopLevelToken`](../wiki/TypeAlias.TopLevelToken)[]

***

### readValue()

> **readValue**(): [`ValueToken`](../wiki/TypeAlias.ValueToken) \| `undefined`

Defined in: [parser/tokenizer.ts:357](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L357)

#### Returns

[`ValueToken`](../wiki/TypeAlias.ValueToken) \| `undefined`

***

### readValueOrThrow()

> **readValueOrThrow**(): [`ValueToken`](../wiki/TypeAlias.ValueToken)

Defined in: [parser/tokenizer.ts:473](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L473)

#### Returns

[`ValueToken`](../wiki/TypeAlias.ValueToken)

***

### ~~readWord()~~

> **readWord**(): [`IdentifierToken`](../wiki/Internal.Class.IdentifierToken)

Defined in: [parser/tokenizer.ts:286](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L286)

#### Returns

[`IdentifierToken`](../wiki/Internal.Class.IdentifierToken)

#### Deprecated

use #readIdentifier instead

***

### remaining()

> **remaining**(): `string`

Defined in: [parser/tokenizer.ts:335](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L335)

#### Returns

`string`

***

### rmatch()

> **rmatch**(`pattern`): `boolean`

Defined in: [parser/tokenizer.ts:511](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L511)

#### Parameters

##### pattern

`string`

#### Returns

`boolean`

***

### skipBlank()

> **skipBlank**(): `void`

Defined in: [parser/tokenizer.ts:526](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L526)

#### Returns

`void`

***

### snapshot()

> **snapshot**(`begin?`): `string`

Defined in: [parser/tokenizer.ts:279](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/parser/tokenizer.ts#L279)

#### Parameters

##### begin?

`number` = `...`

#### Returns

`string`
