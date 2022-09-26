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

[index.ts:172](https://github.com/alexzel/bad-words-next/blob/9d11020/src/index.ts#L172)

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

[index.ts:195](https://github.com/alexzel/bad-words-next/blob/9d11020/src/index.ts#L195)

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

[index.ts:265](https://github.com/alexzel/bad-words-next/blob/9d11020/src/index.ts#L265)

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

[index.ts:280](https://github.com/alexzel/bad-words-next/blob/9d11020/src/index.ts#L280)
