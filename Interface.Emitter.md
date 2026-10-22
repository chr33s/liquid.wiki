[@chr33s/liquid](../wiki/globals) / Emitter

# Interface: Emitter

Defined in: [emitters/emitter.ts:1](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/emitters/emitter.ts#L1)

## Properties

### buffer

> **buffer**: `string`

Defined in: [emitters/emitter.ts:10](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/emitters/emitter.ts#L10)

Buffered string

## Methods

### write()

> **write**(`html`): `void` \| `Promise`\<`void`\>

Defined in: [emitters/emitter.ts:6](https://github.com/chr33s/liquid/blob/80fa712acbaa4f741373a3cf19717cafe39db9f0/src/emitters/emitter.ts#L6)

Write a html value into emitter

#### Parameters

##### html

`any`

string, Drop or other primitive value

#### Returns

`void` \| `Promise`\<`void`\>
