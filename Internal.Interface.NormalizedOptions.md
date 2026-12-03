[@chr33s/liquid](../wiki/globals) / [Internal](../wiki/Internal) / NormalizedOptions

# Interface: NormalizedOptions

Defined in: [liquid-options.ts:130](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L130)

## Extends

- [`LiquidOptions`](../wiki/Interface.LiquidOptions)

## Extended by

- [`NormalizedFullOptions`](../wiki/Internal.Interface.NormalizedFullOptions)

## Properties

### baseUrl?

> `optional` **baseUrl?**: `string`

Defined in: [liquid-options.ts:18](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L18)

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`baseUrl`](../wiki/Interface.LiquidOptions#baseurl)

***

### cache?

> `optional` **cache?**: [`LiquidCache`](../wiki/Internal.TypeAlias.LiquidCache)

Defined in: [liquid-options.ts:134](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L134)

Whether or not to cache resolved templates. Defaults to `false`.

#### Overrides

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`cache`](../wiki/Interface.LiquidOptions#cache)

***

### catchAllErrors?

> `optional` **catchAllErrors?**: `boolean`

Defined in: [liquid-options.ts:44](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L44)

Catch all errors instead of exit upon one. Please note that render errors won't be reached when parse fails.

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`catchAllErrors`](../wiki/Interface.LiquidOptions#catchallerrors)

***

### dateFormat?

> `optional` **dateFormat?**: `string`

Defined in: [liquid-options.ts:52](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L52)

Default date format to use if the date filter doesn't include a format. Defaults to `%A, %B %-e, %Y at %-l:%M %P %z`.

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`dateFormat`](../wiki/Interface.LiquidOptions#dateformat)

***

### dynamicPartials?

> `optional` **dynamicPartials?**: `boolean`

Defined in: [liquid-options.ts:38](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L38)

If set, treat the `filepath` parameter in `{%include filepath %}` and `{%layout filepath%}` as a variable, otherwise as a literal value. Defaults to `true`.

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`dynamicPartials`](../wiki/Interface.LiquidOptions#dynamicpartials)

***

### extname?

> `optional` **extname?**: `string`

Defined in: [liquid-options.ts:32](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L32)

Add a extname (if filepath doesn't include one) before template file lookup. Eg: setting to `".html"` will allow including file by basename. Defaults to `""`.

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`extname`](../wiki/Interface.LiquidOptions#extname)

***

### fs?

> `optional` **fs?**: [`FS`](../wiki/Interface.FS)

Defined in: [liquid-options.ts:76](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L76)

`fs` is used to override the default file-system module with a custom implementation.

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`fs`](../wiki/Interface.LiquidOptions#fs)

***

### globals?

> `optional` **globals?**: `object`

Defined in: [liquid-options.ts:82](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L82)

the global scope passed down to all partial and layout templates, i.e. templates included by `include`, `layout` and `render` tags.

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`globals`](../wiki/Interface.LiquidOptions#globals)

***

### greedy?

> `optional` **greedy?**: `boolean`

Defined in: [liquid-options.ts:74](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L74)

Whether `trim*Left`/`trim*Right` is greedy. When set to `true`, all consecutive blank characters including `\n` will be trimmed regardless of line breaks. Defaults to `true`.

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`greedy`](../wiki/Interface.LiquidOptions#greedy)

***

### groupedExpressions?

> `optional` **groupedExpressions?**: `boolean`

Defined in: [liquid-options.ts:90](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L90)

Allow parenthesized expressions as operands in conditions and loops, e.g. `{% if (foo | upcase) == "BAR" %}`. This is a non-standard extension to Liquid. Defaults to `false`.

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`groupedExpressions`](../wiki/Interface.LiquidOptions#groupedexpressions)

***

### jekyllInclude?

> `optional` **jekyllInclude?**: `boolean`

Defined in: [liquid-options.ts:28](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L28)

Use jekyll style include, pass parameters to `include` variable of current scope. Defaults to `false`.

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`jekyllInclude`](../wiki/Interface.LiquidOptions#jekyllinclude)

***

### jekyllWhere?

> `optional` **jekyllWhere?**: `boolean`

Defined in: [liquid-options.ts:30](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L30)

Use jekyll style where filter, enables array item match. Defaults to `false`.

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`jekyllWhere`](../wiki/Interface.LiquidOptions#jekyllwhere)

***

### jsTruthy?

> `optional` **jsTruthy?**: `boolean`

Defined in: [liquid-options.ts:36](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L36)

Use JavaScript Truthiness. Defaults to `false`.

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`jsTruthy`](../wiki/Interface.LiquidOptions#jstruthy)

***

### keyValueSeparator?

> `optional` **keyValueSeparator?**: `string`

Defined in: [liquid-options.ts:78](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L78)

keyValue separator

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`keyValueSeparator`](../wiki/Interface.LiquidOptions#keyvalueseparator)

***

### layouts?

> `optional` **layouts?**: `string`[]

Defined in: [liquid-options.ts:133](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L133)

A directory or an array of directories from where to resolve layout templates. If it's an array, the files are looked up in the order they occur in the array. Defaults to `root`

#### Overrides

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`layouts`](../wiki/Interface.LiquidOptions#layouts)

***

### lenientIf?

> `optional` **lenientIf?**: `boolean`

Defined in: [liquid-options.ts:48](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L48)

Modifies the behavior of `strictVariables`. If set, a single undefined variable will *not* cause an exception in the context of the `if`/`elsif`/`unless` tag and the `default` filter. Instead, it will evaluate to `false` and `null`, respectively. Irrelevant if `strictVariables` is not set. Defaults to `false`. *

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`lenientIf`](../wiki/Interface.LiquidOptions#lenientif)

***

### locale?

> `optional` **locale?**: `string`

Defined in: [liquid-options.ts:54](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L54)

Default locale, will be used by date filter. Defaults to system locale.

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`locale`](../wiki/Interface.LiquidOptions#locale)

***

### maxDepth?

> `optional` **maxDepth?**: `number`

Defined in: [liquid-options.ts:98](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L98)

For DoS handling, limit nesting depth of `{% render %}`, `{% include %}`, and `{% layout %}` tags. Defaults to `128`.

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`maxDepth`](../wiki/Interface.LiquidOptions#maxdepth)

***

### nestingLimit?

> `optional` **nestingLimit?**: `number`

Defined in: [liquid-options.ts:104](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L104)

For DoS handling, limit parse-time nesting depth of tags and of parenthesized ranges and groups. Deep nesting otherwise
overflows the call stack, and whether that happens depends on the runtime's stack size. Defaults to `100`, the
nesting limit of Shopify Liquid.

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`nestingLimit`](../wiki/Interface.LiquidOptions#nestinglimit)

***

### operators?

> `optional` **operators?**: [`Operators`](../wiki/TypeAlias.Operators)

Defined in: [liquid-options.ts:86](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L86)

An object of operators for conditional statements. Defaults to the regular Liquid operators.

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`operators`](../wiki/Interface.LiquidOptions#operators)

***

### orderedFilterParameters?

> `optional` **orderedFilterParameters?**: `boolean`

Defined in: [liquid-options.ts:88](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L88)

Respect parameter order when using filters like "for ... reversed limit", Defaults to `false`.

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`orderedFilterParameters`](../wiki/Interface.LiquidOptions#orderedfilterparameters)

***

### outputDelimiterLeft?

> `optional` **outputDelimiterLeft?**: `string`

Defined in: [liquid-options.ts:68](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L68)

The left delimiter for liquid outputs. *

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`outputDelimiterLeft`](../wiki/Interface.LiquidOptions#outputdelimiterleft)

***

### outputDelimiterRight?

> `optional` **outputDelimiterRight?**: `string`

Defined in: [liquid-options.ts:70](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L70)

The right delimiter for liquid outputs. *

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`outputDelimiterRight`](../wiki/Interface.LiquidOptions#outputdelimiterright)

***

### outputEscape?

> `optional` **outputEscape?**: [`OutputEscape`](../wiki/Internal.TypeAlias.OutputEscape)

Defined in: [liquid-options.ts:135](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L135)

Default escape filter applied to output values, when set, you'll have to add `| raw` for values don't need to be escaped. Defaults to `undefined`.

#### Overrides

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`outputEscape`](../wiki/Interface.LiquidOptions#outputescape)

***

### outputLengthLimit?

> `optional` **outputLengthLimit?**: `number`

Defined in: [liquid-options.ts:96](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L96)

For DoS handling, limit total output length in one `render()` call.

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`outputLengthLimit`](../wiki/Interface.LiquidOptions#outputlengthlimit)

***

### ownPropertyOnly?

> `optional` **ownPropertyOnly?**: `boolean`

Defined in: [liquid-options.ts:46](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L46)

Limit template property reads on plain scope objects to own properties. Defaults to `true`. See https://github.com/chr33s/liquid/wiki/Tutorials.Document.Security-Model

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`ownPropertyOnly`](../wiki/Interface.LiquidOptions#ownpropertyonly)

***

### parseLimit?

> `optional` **parseLimit?**: `number`

Defined in: [liquid-options.ts:92](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L92)

For DoS handling, limit total length of templates parsed in one `parse()` call. A typical PC can handle 1e8 (100M) characters without issues.

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`parseLimit`](../wiki/Interface.LiquidOptions#parselimit)

***

### partials?

> `optional` **partials?**: `string`[]

Defined in: [liquid-options.ts:132](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L132)

A directory or an array of directories from where to resolve included templates. If it's an array, the files are looked up in the order they occur in the array. Defaults to `root`

#### Overrides

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`partials`](../wiki/Interface.LiquidOptions#partials)

***

### preserveTimezones?

> `optional` **preserveTimezones?**: `boolean`

Defined in: [liquid-options.ts:72](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L72)

Whether input strings to date filter preserve the given timezone *

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`preserveTimezones`](../wiki/Interface.LiquidOptions#preservetimezones)

***

### relativeReference?

> `optional` **relativeReference?**: `boolean`

Defined in: [liquid-options.ts:26](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L26)

Allow refer to layouts/partials by relative pathname. To avoid arbitrary filesystem read, paths been referenced also need to be within corresponding root, partials, layouts. Defaults to `true`.

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`relativeReference`](../wiki/Interface.LiquidOptions#relativereference)

***

### root?

> `optional` **root?**: `string`[]

Defined in: [liquid-options.ts:131](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L131)

A directory or an array of directories from where to resolve layout and include templates, and the filename passed to `.renderFile()`. If it's an array, the files are looked up in the order they occur in the array. Defaults to `["."]`

#### Overrides

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`root`](../wiki/Interface.LiquidOptions#root)

***

### sourceByteLimit?

> `optional` **sourceByteLimit?**: `number`

Defined in: [liquid-options.ts:17](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L17)

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`sourceByteLimit`](../wiki/Interface.LiquidOptions#sourcebytelimit)

***

### strictFilters?

> `optional` **strictFilters?**: `boolean`

Defined in: [liquid-options.ts:40](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L40)

Whether or not to assert filter existence. If set to `false`, undefined filters will be skipped. Otherwise, undefined filters will cause an exception. Defaults to `false`.

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`strictFilters`](../wiki/Interface.LiquidOptions#strictfilters)

***

### strictVariables?

> `optional` **strictVariables?**: `boolean`

Defined in: [liquid-options.ts:42](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L42)

Whether or not to assert variable existence.  If set to `false`, undefined variables will be rendered as empty string.  Otherwise, undefined variables will cause an exception. Defaults to `false`.

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`strictVariables`](../wiki/Interface.LiquidOptions#strictvariables)

***

### tagDelimiterLeft?

> `optional` **tagDelimiterLeft?**: `string`

Defined in: [liquid-options.ts:64](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L64)

The left delimiter for liquid tags. *

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`tagDelimiterLeft`](../wiki/Interface.LiquidOptions#tagdelimiterleft)

***

### tagDelimiterRight?

> `optional` **tagDelimiterRight?**: `string`

Defined in: [liquid-options.ts:66](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L66)

The right delimiter for liquid tags. *

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`tagDelimiterRight`](../wiki/Interface.LiquidOptions#tagdelimiterright)

***

### templateLimit?

> `optional` **templateLimit?**: `number`

Defined in: [liquid-options.ts:94](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L94)

For DoS handling, limit total renders of tag/HTML/output in one `render()` call.

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`templateLimit`](../wiki/Interface.LiquidOptions#templatelimit)

***

### templates?

> `optional` **templates?**: `object`

Defined in: [liquid-options.ts:80](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L80)

Render from an in-memory `templates` mapping instead of the file system. When `templates` is set, Liquid uses the provided mapping for template lookup (including includes, layouts, and partials), and file-system options such as `fs`, `root`, `partials`, `layouts`, and `relativeReference` are effectively bypassed for those lookups.

#### Index Signature

\[`key`: `string`\]: `string`

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`templates`](../wiki/Interface.LiquidOptions#templates)

***

### timezoneOffset?

> `optional` **timezoneOffset?**: `string` \| `number`

Defined in: [liquid-options.ts:50](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L50)

JavaScript timezone name or timezoneOffset for `date` filter, default to local time. That means if you're in Australia (UTC+10), it'll default to `-600` or `Australia/Lindeman`

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`timezoneOffset`](../wiki/Interface.LiquidOptions#timezoneoffset)

***

### trimOutputLeft?

> `optional` **trimOutputLeft?**: `boolean`

Defined in: [liquid-options.ts:62](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L62)

Similar to `trimOutputRight`, whereas the `\n` is exclusive. Defaults to `false`. See Whitespace Control for details.

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`trimOutputLeft`](../wiki/Interface.LiquidOptions#trimoutputleft)

***

### trimOutputRight?

> `optional` **trimOutputRight?**: `boolean`

Defined in: [liquid-options.ts:60](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L60)

Strip blank characters (including ` `, `\t`, and `\r`) from the right of values (`{{ }}`) until `\n` (inclusive). Defaults to `false`.

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`trimOutputRight`](../wiki/Interface.LiquidOptions#trimoutputright)

***

### trimTagLeft?

> `optional` **trimTagLeft?**: `boolean`

Defined in: [liquid-options.ts:58](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L58)

Similar to `trimTagRight`, whereas the `\n` is exclusive. Defaults to `false`. See Whitespace Control for details.

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`trimTagLeft`](../wiki/Interface.LiquidOptions#trimtagleft)

***

### trimTagRight?

> `optional` **trimTagRight?**: `boolean`

Defined in: [liquid-options.ts:56](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/liquid-options.ts#L56)

Strip blank characters (including ` `, `\t`, and `\r`) from the right of tags (`{% %}`) until `\n` (inclusive). Defaults to `false`.

#### Inherited from

[`LiquidOptions`](../wiki/Interface.LiquidOptions).[`trimTagRight`](../wiki/Interface.LiquidOptions#trimtagright)
