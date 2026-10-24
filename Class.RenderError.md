[@chr33s/liquid](../wiki/globals) / RenderError

# Class: RenderError

Defined in: [util/error.ts:45](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/util/error.ts#L45)

## Extends

- [`LiquidError`](../wiki/Class.LiquidError)

## Constructors

### Constructor

> **new RenderError**(`err`, `tpl`): `RenderError`

Defined in: [util/error.ts:47](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/util/error.ts#L47)

#### Parameters

##### err

`Error`

##### tpl

[`Template`](../wiki/Interface.Template)

#### Returns

`RenderError`

#### Overrides

[`LiquidError`](../wiki/Class.LiquidError).[`constructor`](../wiki/Class.LiquidError#constructor)

## Properties

### code

> `readonly` **code**: `"RENDER_ERROR"` = `'RENDER_ERROR'`

Defined in: [util/error.ts:46](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/util/error.ts#L46)

#### Overrides

[`LiquidError`](../wiki/Class.LiquidError).[`code`](../wiki/Class.LiquidError#code)

***

### context

> **context**: `string` = `''`

Defined in: [util/error.ts:8](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/util/error.ts#L8)

#### Inherited from

[`LiquidError`](../wiki/Class.LiquidError).[`context`](../wiki/Class.LiquidError#context)

***

### originalError?

> `optional` **originalError?**: `Error`

Defined in: [util/error.ts:9](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/util/error.ts#L9)

#### Inherited from

[`LiquidError`](../wiki/Class.LiquidError).[`originalError`](../wiki/Class.LiquidError#originalerror)

***

### token

> **token**: [`Token`](../wiki/Class.Token)

Defined in: [util/error.ts:7](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/util/error.ts#L7)

#### Inherited from

[`LiquidError`](../wiki/Class.LiquidError).[`token`](../wiki/Class.LiquidError#token)

## Methods

### update()

> `protected` **update**(): `void`

Defined in: [util/error.ts:15](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/util/error.ts#L15)

#### Returns

`void`

#### Inherited from

[`LiquidError`](../wiki/Class.LiquidError).[`update`](../wiki/Class.LiquidError#update)

***

### is()

> `static` **is**(`obj`): `obj is RenderError`

Defined in: [util/error.ts:53](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/util/error.ts#L53)

#### Parameters

##### obj

`unknown`

#### Returns

`obj is RenderError`

#### Overrides

[`LiquidError`](../wiki/Class.LiquidError).[`is`](../wiki/Class.LiquidError#is)
