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

[index.ts:84](https://github.com/alexzel/bad-words-next/blob/74835eb/src/index.ts#L84)

___

### data

• `Optional` **data**: [`Data`](../wiki/Data)

Dictionary data

#### Defined in

[index.ts:58](https://github.com/alexzel/bad-words-next/blob/74835eb/src/index.ts#L58)

___

### maxCacheSize

• `Optional` **maxCacheSize**: `number`

Max items to store in cache

**`Default Value`**

100

#### Defined in

[index.ts:91](https://github.com/alexzel/bad-words-next/blob/74835eb/src/index.ts#L91)

___

### placeholder

• `Optional` **placeholder**: `string`

Filter placeholder

**`Default Value`**

<code>'***'</code>

#### Defined in

[index.ts:65](https://github.com/alexzel/bad-words-next/blob/74835eb/src/index.ts#L65)

___

### spaceChars

• `Optional` **spaceChars**: `string`[]

Pseudo space chars, a list of values for `_` symbol replacement in a dictionary word string

**`Default Value`**

<code>['', '.', '-', ';', '|']</code>

#### Defined in

[index.ts:78](https://github.com/alexzel/bad-words-next/blob/74835eb/src/index.ts#L78)

___

### specialChars

• `Optional` **specialChars**: `RegExp`

Special chars to allow on start and/or end of a word

**`Default Value`**

<code>/\d|[!@#$%^&*()[\\];:'",.?\\-_=+~`|]|a|(?:the)|(?:el)|(?:la)/</code>

#### Defined in

[index.ts:72](https://github.com/alexzel/bad-words-next/blob/74835eb/src/index.ts#L72)
