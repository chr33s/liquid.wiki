[@chr33s/liquid](../wiki/globals) / PartialScope

# Interface: PartialScope

Defined in: [template/template.ts:12](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/template/template.ts#L12)

Scope information used when analyzing partial templates.

## Properties

### isolated

> **isolated**: `boolean`

Defined in: [template/template.ts:23](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/template/template.ts#L23)

If `true`, names in `scope` will be added to a new, isolated scope before
analyzing any child templates, without access to the parent template's scope.

***

### name

> **name**: `string`

Defined in: [template/template.ts:17](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/template/template.ts#L17)

The name of the partial template. We need this to make sure we only analyze
each template once.

***

### scope

> **scope**: `Iterable`\<`string` \| \[`string`, [`Argument`](../wiki/Internal.TypeAlias.Argument)\]\>

Defined in: [template/template.ts:31](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/template/template.ts#L31)

A list of names that will be in scope for the child template.

If an item is a [string, Argument] tuple, the string is considered an alias
for the argument.
