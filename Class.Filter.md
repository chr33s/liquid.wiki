[@chr33s/liquid](../wiki/globals) / Filter

# Class: Filter

Defined in: [template/filter.ts:9](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/template/filter.ts#L9)

## Constructors

### Constructor

> **new Filter**(`token`, `options`, `liquid`): `Filter`

Defined in: [template/filter.ts:18](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/template/filter.ts#L18)

#### Parameters

##### token

[`FilterToken`](../wiki/Interface.FilterToken)

##### options

[`FilterImplOptions`](../wiki/TypeAlias.FilterImplOptions) \| `undefined`

##### liquid

[`Liquid`](../wiki/Class.Liquid)

#### Returns

`Filter`

## Properties

### args

> **args**: [`FilterArg`](../wiki/Internal.TypeAlias.FilterArg)[]

Defined in: [template/filter.ts:11](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/template/filter.ts#L11)

***

### lenient

> `readonly` **lenient**: `boolean`

Defined in: [template/filter.ts:13](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/template/filter.ts#L13)

***

### name

> **name**: `string`

Defined in: [template/filter.ts:10](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/template/filter.ts#L10)

***

### raw

> `readonly` **raw**: `boolean`

Defined in: [template/filter.ts:12](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/template/filter.ts#L12)

***

### token

> `readonly` **token**: [`FilterToken`](../wiki/Interface.FilterToken)

Defined in: [template/filter.ts:16](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/template/filter.ts#L16)

## Methods

### render()

> **render**(`value`, `context`): `IterableIterator`\<`unknown`\>

Defined in: [template/filter.ts:27](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/template/filter.ts#L27)

#### Parameters

##### value

`any`

##### context

[`Context`](../wiki/Class.Context)

#### Returns

`IterableIterator`\<`unknown`\>
