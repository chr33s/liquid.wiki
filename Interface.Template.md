[@chr33s/liquid](../wiki/globals) / Template

# Interface: Template

Defined in: [template/template.ts:34](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/template/template.ts#L34)

## Properties

### token

> **token**: [`Token`](../wiki/Class.Token)

Defined in: [template/template.ts:35](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/template/template.ts#L35)

## Methods

### arguments()?

> `optional` **arguments**(): [`Arguments`](../wiki/TypeAlias.Arguments)

Defined in: [template/template.ts:38](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/template/template.ts#L38)

#### Returns

[`Arguments`](../wiki/TypeAlias.Arguments)

***

### blockScope()?

> `optional` **blockScope**(`child?`): `Iterable`\<`string`\>

Defined in: [template/template.ts:39](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/template/template.ts#L39)

#### Parameters

##### child?

`Template`

#### Returns

`Iterable`\<`string`\>

***

### children()?

> `optional` **children**(`partials`, `options?`): `Generator`\<`unknown`, `Template`[]\>

Defined in: [template/template.ts:37](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/template/template.ts#L37)

#### Parameters

##### partials

`boolean`

##### options?

[`OperationOptions`](../wiki/Interface.OperationOptions)

#### Returns

`Generator`\<`unknown`, `Template`[]\>

***

### localScope()?

> `optional` **localScope**(): `Iterable`\<[`IdentifierToken`](../wiki/Internal.Class.IdentifierToken) \| [`QuotedToken`](../wiki/Interface.QuotedToken)\>

Defined in: [template/template.ts:40](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/template/template.ts#L40)

#### Returns

`Iterable`\<[`IdentifierToken`](../wiki/Internal.Class.IdentifierToken) \| [`QuotedToken`](../wiki/Interface.QuotedToken)\>

***

### partialScope()?

> `optional` **partialScope**(): [`PartialScope`](../wiki/Interface.PartialScope) \| `undefined`

Defined in: [template/template.ts:41](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/template/template.ts#L41)

#### Returns

[`PartialScope`](../wiki/Interface.PartialScope) \| `undefined`

***

### render()

> **render**(`ctx`, `emitter`): `any`

Defined in: [template/template.ts:36](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/template/template.ts#L36)

#### Parameters

##### ctx

[`Context`](../wiki/Class.Context)

##### emitter

[`Emitter`](../wiki/Interface.Emitter)

#### Returns

`any`
