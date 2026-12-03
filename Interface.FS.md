[@chr33s/liquid](../wiki/globals) / FS

# Interface: FS

Defined in: [fs/fs.ts:8](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/fs/fs.ts#L8)

## Properties

### contains?

> `optional` **contains?**: (`root`, `file`, `options?`) => `boolean` \| `Promise`\<`boolean`\>

Defined in: [fs/fs.ts:12](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/fs/fs.ts#L12)

#### Parameters

##### root

`string`

##### file

`string`

##### options?

[`OperationOptions`](../wiki/Interface.OperationOptions)

#### Returns

`boolean` \| `Promise`\<`boolean`\>

***

### dirname?

> `optional` **dirname?**: (`file`) => `string`

Defined in: [fs/fs.ts:14](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/fs/fs.ts#L14)

#### Parameters

##### file

`string`

#### Returns

`string`

***

### exists

> **exists**: (`filepath`, `options?`) => `boolean` \| `Promise`\<`boolean`\>

Defined in: [fs/fs.ts:9](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/fs/fs.ts#L9)

#### Parameters

##### filepath

`string`

##### options?

[`OperationOptions`](../wiki/Interface.OperationOptions)

#### Returns

`boolean` \| `Promise`\<`boolean`\>

***

### fallback?

> `optional` **fallback?**: (`file`) => `string` \| `undefined`

Defined in: [fs/fs.ts:15](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/fs/fs.ts#L15)

#### Parameters

##### file

`string`

#### Returns

`string` \| `undefined`

***

### readFile

> **readFile**: (`filepath`, `options?`) => `string` \| `Promise`\<`string`\>

Defined in: [fs/fs.ts:10](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/fs/fs.ts#L10)

#### Parameters

##### filepath

`string`

##### options?

[`FileReadOptions`](../wiki/Interface.FileReadOptions)

#### Returns

`string` \| `Promise`\<`string`\>

***

### resolve

> **resolve**: (`dir`, `file`, `ext`) => `string`

Defined in: [fs/fs.ts:11](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/fs/fs.ts#L11)

#### Parameters

##### dir

`string`

##### file

`string`

##### ext

`string`

#### Returns

`string`

***

### sep?

> `optional` **sep?**: `string`

Defined in: [fs/fs.ts:13](https://github.com/chr33s/liquid/blob/6206841e0ad66a706dcf00c1232e7216c26cfa8d/src/fs/fs.ts#L13)
