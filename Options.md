# Interface: Options

Constructor options

## Table of contents

### Properties

- [confusables](../wiki/Options#confusables)
- [data](../wiki/Options#data)
- [maxCacheSize](../wiki/Options#maxcachesize)
- [placeholder](../wiki/Options#placeholder)
- [spaceChars](../wiki/Options#spacechars)
- [specialChars](../wiki/Options#specialchars)

## Properties

### confusables

• `Optional` **confusables**: `string`[]

List of dictionary ids to apply transformations from [confusables](https://github.com/gc/confusables) npm package

**`Default Value`**

<code>['en', 'es', 'de', 'ru_lat']</code>

#### Defined in

[index.ts:82](https://github.com/alexzel/bad-words-next/blob/fd5c5af/src/index.ts#L82)

___

### data

• `Optional` **data**: [`Data`](../wiki/Data)

Dictionary data

#### Defined in

[index.ts:56](https://github.com/alexzel/bad-words-next/blob/fd5c5af/src/index.ts#L56)

___

### maxCacheSize

• `Optional` **maxCacheSize**: `number`

Max items to store in cache

**`Default Value`**

100

#### Defined in

[index.ts:89](https://github.com/alexzel/bad-words-next/blob/fd5c5af/src/index.ts#L89)

___

### placeholder

• `Optional` **placeholder**: `string`

Filter placeholder

**`Default Value`**

<code>'***'</code>

#### Defined in

[index.ts:63](https://github.com/alexzel/bad-words-next/blob/fd5c5af/src/index.ts#L63)

___

### spaceChars

• `Optional` **spaceChars**: `string`[]

Pseudo space chars, a list of values for `_` symbol replacement in a dictionary word string

**`Default Value`**

<code>['', '.', '-', ';', '|']</code>

#### Defined in

[index.ts:76](https://github.com/alexzel/bad-words-next/blob/fd5c5af/src/index.ts#L76)

___

### specialChars

• `Optional` **specialChars**: `RegExp`

Special chars to allow on start and/or end of a word

**`Default Value`**

<code>/\d|[!@#$%^&*()[\\];:'",.?\\-_=+~`|]|a|(?:the)|(?:el)|(?:la)/</code>

#### Defined in

[index.ts:70](https://github.com/alexzel/bad-words-next/blob/fd5c5af/src/index.ts#L70)
