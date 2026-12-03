[@chr33s/liquid](../wiki/globals) / [Internal](../wiki/Internal) / NormalizedFullOptions

# Interface: NormalizedFullOptions

Defined in: [liquid-options.ts:138](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L138)

## Extends

- [`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions)

## Properties

### baseUrl?

> `optional` **baseUrl?**: `string`

Defined in: [liquid-options.ts:18](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L18)

#### Inherited from

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`baseUrl`](../wiki/Internal.Interface.NormalizedOptions#baseurl)

***

### cache?

> `optional` **cache?**: [`LiquidCache`](../wiki/Internal.TypeAlias.LiquidCache)

Defined in: [liquid-options.ts:145](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L145)

Whether or not to cache resolved templates. Defaults to `false`.

#### Overrides

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`cache`](../wiki/Internal.Interface.NormalizedOptions#cache)

***

### catchAllErrors?

> `optional` **catchAllErrors?**: `boolean`

Defined in: [liquid-options.ts:44](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L44)

Catch all errors instead of exit upon one. Please note that render errors won't be reached when parse fails.

#### Inherited from

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`catchAllErrors`](../wiki/Internal.Interface.NormalizedOptions#catchallerrors)

***

### dateFormat

> **dateFormat**: `string`

Defined in: [liquid-options.ts:153](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L153)

Default date format to use if the date filter doesn't include a format. Defaults to `%A, %B %-e, %Y at %-l:%M %P %z`.

#### Overrides

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`dateFormat`](../wiki/Internal.Interface.NormalizedOptions#dateformat)

***

### dynamicPartials

> **dynamicPartials**: `boolean`

Defined in: [liquid-options.ts:147](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L147)

If set, treat the `filepath` parameter in `{%include filepath %}` and `{%layout filepath%}` as a variable, otherwise as a literal value. Defaults to `true`.

#### Overrides

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`dynamicPartials`](../wiki/Internal.Interface.NormalizedOptions#dynamicpartials)

***

### extname

> **extname**: `string`

Defined in: [liquid-options.ts:144](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L144)

Add a extname (if filepath doesn't include one) before template file lookup. Eg: setting to `".html"` will allow including file by basename. Defaults to `""`.

#### Overrides

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`extname`](../wiki/Internal.Interface.NormalizedOptions#extname)

***

### fs

> **fs**: [`FS`](../wiki/Interface.FS)

Defined in: [liquid-options.ts:148](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L148)

`fs` is used to override the default file-system module with a custom implementation.

#### Overrides

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`fs`](../wiki/Internal.Interface.NormalizedOptions#fs)

***

### globals

> **globals**: `object`

Defined in: [liquid-options.ts:165](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L165)

the global scope passed down to all partial and layout templates, i.e. templates included by `include`, `layout` and `render` tags.

#### Overrides

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`globals`](../wiki/Internal.Interface.NormalizedOptions#globals)

***

### greedy

> **greedy**: `boolean`

Defined in: [liquid-options.ts:164](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L164)

Whether `trim*Left`/`trim*Right` is greedy. When set to `true`, all consecutive blank characters including `\n` will be trimmed regardless of line breaks. Defaults to `true`.

#### Overrides

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`greedy`](../wiki/Internal.Interface.NormalizedOptions#greedy)

***

### groupedExpressions

> **groupedExpressions**: `boolean`

Defined in: [liquid-options.ts:167](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L167)

Allow parenthesized expressions as operands in conditions and loops, e.g. `{% if (foo | upcase) == "BAR" %}`. This is a non-standard extension to Liquid. Defaults to `false`.

#### Overrides

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`groupedExpressions`](../wiki/Internal.Interface.NormalizedOptions#groupedexpressions)

***

### jekyllInclude

> **jekyllInclude**: `boolean`

Defined in: [liquid-options.ts:143](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L143)

Use jekyll style include, pass parameters to `include` variable of current scope. Defaults to `false`.

#### Overrides

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`jekyllInclude`](../wiki/Internal.Interface.NormalizedOptions#jekyllinclude)

***

### jekyllWhere?

> `optional` **jekyllWhere?**: `boolean`

Defined in: [liquid-options.ts:30](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L30)

Use jekyll style where filter, enables array item match. Defaults to `false`.

#### Inherited from

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`jekyllWhere`](../wiki/Internal.Interface.NormalizedOptions#jekyllwhere)

***

### jsTruthy

> **jsTruthy**: `boolean`

Defined in: [liquid-options.ts:146](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L146)

Use JavaScript Truthiness. Defaults to `false`.

#### Overrides

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`jsTruthy`](../wiki/Internal.Interface.NormalizedOptions#jstruthy)

***

### keyValueSeparator?

> `optional` **keyValueSeparator?**: `string`

Defined in: [liquid-options.ts:78](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L78)

keyValue separator

#### Inherited from

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`keyValueSeparator`](../wiki/Internal.Interface.NormalizedOptions#keyvalueseparator)

***

### layouts

> **layouts**: `string`[]

Defined in: [liquid-options.ts:141](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L141)

A directory or an array of directories from where to resolve layout templates. If it's an array, the files are looked up in the order they occur in the array. Defaults to `root`

#### Overrides

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`layouts`](../wiki/Internal.Interface.NormalizedOptions#layouts)

***

### lenientIf

> **lenientIf**: `boolean`

Defined in: [liquid-options.ts:152](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L152)

Modifies the behavior of `strictVariables`. If set, a single undefined variable will *not* cause an exception in the context of the `if`/`elsif`/`unless` tag and the `default` filter. Instead, it will evaluate to `false` and `null`, respectively. Irrelevant if `strictVariables` is not set. Defaults to `false`. *

#### Overrides

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`lenientIf`](../wiki/Internal.Interface.NormalizedOptions#lenientif)

***

### locale

> **locale**: `string`

Defined in: [liquid-options.ts:154](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L154)

Default locale, will be used by date filter. Defaults to system locale.

#### Overrides

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`locale`](../wiki/Internal.Interface.NormalizedOptions#locale)

***

### maxDepth

> **maxDepth**: `number`

Defined in: [liquid-options.ts:171](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L171)

For DoS handling, limit nesting depth of `{% render %}`, `{% include %}`, and `{% layout %}` tags. Defaults to `128`.

#### Overrides

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`maxDepth`](../wiki/Internal.Interface.NormalizedOptions#maxdepth)

***

### nestingLimit

> **nestingLimit**: `number`

Defined in: [liquid-options.ts:172](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L172)

For DoS handling, limit parse-time nesting depth of tags and of parenthesized ranges and groups. Deep nesting otherwise
overflows the call stack, and whether that happens depends on the runtime's stack size. Defaults to `100`, the
nesting limit of Shopify Liquid.

#### Overrides

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`nestingLimit`](../wiki/Internal.Interface.NormalizedOptions#nestinglimit)

***

### operators

> **operators**: [`Operators`](../wiki/TypeAlias.Operators)

Defined in: [liquid-options.ts:166](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L166)

An object of operators for conditional statements. Defaults to the regular Liquid operators.

#### Overrides

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`operators`](../wiki/Internal.Interface.NormalizedOptions#operators)

***

### orderedFilterParameters?

> `optional` **orderedFilterParameters?**: `boolean`

Defined in: [liquid-options.ts:88](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L88)

Respect parameter order when using filters like "for ... reversed limit", Defaults to `false`.

#### Inherited from

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`orderedFilterParameters`](../wiki/Internal.Interface.NormalizedOptions#orderedfilterparameters)

***

### outputDelimiterLeft

> **outputDelimiterLeft**: `string`

Defined in: [liquid-options.ts:161](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L161)

The left delimiter for liquid outputs. *

#### Overrides

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`outputDelimiterLeft`](../wiki/Internal.Interface.NormalizedOptions#outputdelimiterleft)

***

### outputDelimiterRight

> **outputDelimiterRight**: `string`

Defined in: [liquid-options.ts:162](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L162)

The right delimiter for liquid outputs. *

#### Overrides

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`outputDelimiterRight`](../wiki/Internal.Interface.NormalizedOptions#outputdelimiterright)

***

### outputEscape?

> `optional` **outputEscape?**: [`OutputEscape`](../wiki/Internal.TypeAlias.OutputEscape)

Defined in: [liquid-options.ts:135](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L135)

Default escape filter applied to output values, when set, you'll have to add `| raw` for values don't need to be escaped. Defaults to `undefined`.

#### Inherited from

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`outputEscape`](../wiki/Internal.Interface.NormalizedOptions#outputescape)

***

### outputLengthLimit

> **outputLengthLimit**: `number`

Defined in: [liquid-options.ts:170](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L170)

For DoS handling, limit total output length in one `render()` call.

#### Overrides

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`outputLengthLimit`](../wiki/Internal.Interface.NormalizedOptions#outputlengthlimit)

***

### ownPropertyOnly

> **ownPropertyOnly**: `boolean`

Defined in: [liquid-options.ts:151](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L151)

Limit template property reads on plain scope objects to own properties. Defaults to `true`. See https://github.com/chr33s/liquid/wiki/Tutorials.Document.Security-Model

#### Overrides

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`ownPropertyOnly`](../wiki/Internal.Interface.NormalizedOptions#ownpropertyonly)

***

### parseLimit

> **parseLimit**: `number`

Defined in: [liquid-options.ts:168](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L168)

For DoS handling, limit total length of templates parsed in one `parse()` call. A typical PC can handle 1e8 (100M) characters without issues.

#### Overrides

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`parseLimit`](../wiki/Internal.Interface.NormalizedOptions#parselimit)

***

### partials

> **partials**: `string`[]

Defined in: [liquid-options.ts:140](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L140)

A directory or an array of directories from where to resolve included templates. If it's an array, the files are looked up in the order they occur in the array. Defaults to `root`

#### Overrides

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`partials`](../wiki/Internal.Interface.NormalizedOptions#partials)

***

### preserveTimezones

> **preserveTimezones**: `boolean`

Defined in: [liquid-options.ts:163](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L163)

Whether input strings to date filter preserve the given timezone *

#### Overrides

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`preserveTimezones`](../wiki/Internal.Interface.NormalizedOptions#preservetimezones)

***

### relativeReference

> **relativeReference**: `boolean`

Defined in: [liquid-options.ts:142](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L142)

Allow refer to layouts/partials by relative pathname. To avoid arbitrary filesystem read, paths been referenced also need to be within corresponding root, partials, layouts. Defaults to `true`.

#### Overrides

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`relativeReference`](../wiki/Internal.Interface.NormalizedOptions#relativereference)

***

### root

> **root**: `string`[]

Defined in: [liquid-options.ts:139](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L139)

A directory or an array of directories from where to resolve layout and include templates, and the filename passed to `.renderFile()`. If it's an array, the files are looked up in the order they occur in the array. Defaults to `["."]`

#### Overrides

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`root`](../wiki/Internal.Interface.NormalizedOptions#root)

***

### sourceByteLimit?

> `optional` **sourceByteLimit?**: `number`

Defined in: [liquid-options.ts:17](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L17)

#### Inherited from

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`sourceByteLimit`](../wiki/Internal.Interface.NormalizedOptions#sourcebytelimit)

***

### strictFilters

> **strictFilters**: `boolean`

Defined in: [liquid-options.ts:149](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L149)

Whether or not to assert filter existence. If set to `false`, undefined filters will be skipped. Otherwise, undefined filters will cause an exception. Defaults to `false`.

#### Overrides

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`strictFilters`](../wiki/Internal.Interface.NormalizedOptions#strictfilters)

***

### strictVariables

> **strictVariables**: `boolean`

Defined in: [liquid-options.ts:150](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L150)

Whether or not to assert variable existence.  If set to `false`, undefined variables will be rendered as empty string.  Otherwise, undefined variables will cause an exception. Defaults to `false`.

#### Overrides

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`strictVariables`](../wiki/Internal.Interface.NormalizedOptions#strictvariables)

***

### tagDelimiterLeft

> **tagDelimiterLeft**: `string`

Defined in: [liquid-options.ts:159](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L159)

The left delimiter for liquid tags. *

#### Overrides

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`tagDelimiterLeft`](../wiki/Internal.Interface.NormalizedOptions#tagdelimiterleft)

***

### tagDelimiterRight

> **tagDelimiterRight**: `string`

Defined in: [liquid-options.ts:160](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L160)

The right delimiter for liquid tags. *

#### Overrides

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`tagDelimiterRight`](../wiki/Internal.Interface.NormalizedOptions#tagdelimiterright)

***

### templateLimit

> **templateLimit**: `number`

Defined in: [liquid-options.ts:169](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L169)

For DoS handling, limit total renders of tag/HTML/output in one `render()` call.

#### Overrides

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`templateLimit`](../wiki/Internal.Interface.NormalizedOptions#templatelimit)

***

### templates?

> `optional` **templates?**: `object`

Defined in: [liquid-options.ts:80](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L80)

Render from an in-memory `templates` mapping instead of the file system. When `templates` is set, Liquid uses the provided mapping for template lookup (including includes, layouts, and partials), and file-system options such as `fs`, `root`, `partials`, `layouts`, and `relativeReference` are effectively bypassed for those lookups.

#### Index Signature

\[`key`: `string`\]: `string`

#### Inherited from

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`templates`](../wiki/Internal.Interface.NormalizedOptions#templates)

***

### timezoneOffset?

> `optional` **timezoneOffset?**: `string` \| `number`

Defined in: [liquid-options.ts:50](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L50)

JavaScript timezone name or timezoneOffset for `date` filter, default to local time. That means if you're in Australia (UTC+10), it'll default to `-600` or `Australia/Lindeman`

#### Inherited from

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`timezoneOffset`](../wiki/Internal.Interface.NormalizedOptions#timezoneoffset)

***

### trimOutputLeft

> **trimOutputLeft**: `boolean`

Defined in: [liquid-options.ts:158](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L158)

Similar to `trimOutputRight`, whereas the `\n` is exclusive. Defaults to `false`. See Whitespace Control for details.

#### Overrides

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`trimOutputLeft`](../wiki/Internal.Interface.NormalizedOptions#trimoutputleft)

***

### trimOutputRight

> **trimOutputRight**: `boolean`

Defined in: [liquid-options.ts:157](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L157)

Strip blank characters (including ` `, `\t`, and `\r`) from the right of values (`{{ }}`) until `\n` (inclusive). Defaults to `false`.

#### Overrides

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`trimOutputRight`](../wiki/Internal.Interface.NormalizedOptions#trimoutputright)

***

### trimTagLeft

> **trimTagLeft**: `boolean`

Defined in: [liquid-options.ts:156](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L156)

Similar to `trimTagRight`, whereas the `\n` is exclusive. Defaults to `false`. See Whitespace Control for details.

#### Overrides

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`trimTagLeft`](../wiki/Internal.Interface.NormalizedOptions#trimtagleft)

***

### trimTagRight

> **trimTagRight**: `boolean`

Defined in: [liquid-options.ts:155](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L155)

Strip blank characters (including ` `, `\t`, and `\r`) from the right of tags (`{% %}`) until `\n` (inclusive). Defaults to `false`.

#### Overrides

[`NormalizedOptions`](../wiki/Internal.Interface.NormalizedOptions).[`trimTagRight`](../wiki/Internal.Interface.NormalizedOptions#trimtagright)
