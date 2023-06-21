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

[index.ts:195](https://github.com/alexzel/bad-words-next/blob/6245fd5/src/index.ts#L195)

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

[index.ts:218](https://github.com/alexzel/bad-words-next/blob/6245fd5/src/index.ts#L218)

___

### check

▸ **check**(`str`): `boolean`

Check whether the input string contains bad words or not

#### Parameters

| Name | Type |
| :------ | :------ |
| `str` | `string` |

#### Returns

`boolean`

#### Defined in

[index.ts:309](https://github.com/alexzel/bad-words-next/blob/6245fd5/src/index.ts#L309)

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

[index.ts:325](https://github.com/alexzel/bad-words-next/blob/6245fd5/src/index.ts#L325)
