# Class: BadWordsNext

Main library class implementing profanity filtering and detection

## Table of contents

### Constructors

- [constructor](../wiki/BadWordsNext#constructor)

### Methods

- [add](../wiki/BadWordsNext#add)
- [check](../wiki/BadWordsNext#check)
- [filter](../wiki/BadWordsNext#filter)

## Constructors

### constructor

• **new BadWordsNext**(`opts?`)

Create an instance of BadWordsNext class

#### Parameters

| Name | Type |
| :------ | :------ |
| `opts?` | [`Options`](../wiki/Options) |

#### Defined in

[index.ts:209](https://github.com/alexzel/bad-words-next/blob/4642b63/src/index.ts#L209)

## Methods

### add

▸ **add**(`data`): `void`

Add dictionary data for bad words filtering and detection

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | [`Data`](../wiki/Data) | Dictionary data |

#### Returns

`void`

#### Defined in

[index.ts:244](https://github.com/alexzel/bad-words-next/blob/4642b63/src/index.ts#L244)

___

### check

▸ **check**(`word`): `boolean`

Check whether the particular word is bad or not

#### Parameters

| Name | Type |
| :------ | :------ |
| `word` | `string` |

#### Returns

`boolean`

#### Defined in

[index.ts:352](https://github.com/alexzel/bad-words-next/blob/4642b63/src/index.ts#L352)

___

### filter

▸ **filter**(`str`, `onCatch?`): `string`

Filter bad words in the input string and replace them with a placeholder

#### Parameters

| Name | Type |
| :------ | :------ |
| `str` | `string` |
| `onCatch?` | (`badword`: `string`) => `void` |

#### Returns

`string`

#### Defined in

[index.ts:391](https://github.com/alexzel/bad-words-next/blob/4642b63/src/index.ts#L391)
