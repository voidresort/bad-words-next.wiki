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

[index.ts:186](https://github.com/alexzel/bad-words-next/blob/74835eb/src/index.ts#L186)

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

[index.ts:209](https://github.com/alexzel/bad-words-next/blob/74835eb/src/index.ts#L209)

___

### check

▸ **check**(`str`): `Boolean`

Check whether the input string contains bad words or not

#### Parameters

| Name | Type |
| :------ | :------ |
| `str` | `string` |

#### Returns

`Boolean`

#### Defined in

[index.ts:300](https://github.com/alexzel/bad-words-next/blob/74835eb/src/index.ts#L300)

___

### filter

▸ **filter**(`str`): `string`

Filter bad words in the input string and replace them with a placeholder

#### Parameters

| Name | Type |
| :------ | :------ |
| `str` | `string` |

#### Returns

`string`

#### Defined in

[index.ts:315](https://github.com/alexzel/bad-words-next/blob/74835eb/src/index.ts#L315)
