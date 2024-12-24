# Interface: Options

Constructor options

## Table of contents

### Properties

- [confusables](../wiki/Options#confusables)
- [data](../wiki/Options#data)
- [exclusions](../wiki/Options#exclusions)
- [maxCacheSize](../wiki/Options#maxcachesize)
- [placeholder](../wiki/Options#placeholder)
- [placeholderMode](../wiki/Options#placeholdermode)
- [spaceChars](../wiki/Options#spacechars)
- [specialChars](../wiki/Options#specialchars)

## Properties

### confusables

• `Optional` **confusables**: `string`[]

List of dictionary ids to apply transformations from [confusables](https://github.com/gc/confusables) npm package

**`Default Value`**

<code>['en', 'es', 'de', 'ru_lat']</code>

#### Defined in

[index.ts:93](https://github.com/alexzel/bad-words-next/blob/4642b63/src/index.ts#L93)

___

### data

• `Optional` **data**: [`Data`](../wiki/Data)

Dictionary data

#### Defined in

[index.ts:60](https://github.com/alexzel/bad-words-next/blob/4642b63/src/index.ts#L60)

___

### exclusions

• `Optional` **exclusions**: `string`[]

The list of exclusions

#### Defined in

[index.ts:105](https://github.com/alexzel/bad-words-next/blob/4642b63/src/index.ts#L105)

___

### maxCacheSize

• `Optional` **maxCacheSize**: `number`

Max items to store in the internal cache

**`Default Value`**

100

#### Defined in

[index.ts:100](https://github.com/alexzel/bad-words-next/blob/4642b63/src/index.ts#L100)

___

### placeholder

• `Optional` **placeholder**: `string`

Filter placeholder

**`Default Value`**

<code>'***'</code>

#### Defined in

[index.ts:67](https://github.com/alexzel/bad-words-next/blob/4642b63/src/index.ts#L67)

___

### placeholderMode

• `Optional` **placeholderMode**: [`PlaceholderMode`](../wiki/Home#placeholdermode)

Placeholder mode to either replace with or repeat the placeholder

**`Default Value`**

<code>'replace'</code>

#### Defined in

[index.ts:74](https://github.com/alexzel/bad-words-next/blob/4642b63/src/index.ts#L74)

___

### spaceChars

• `Optional` **spaceChars**: `string`[]

Pseudo space chars, a list of values for `_` symbol replacement in a dictionary word string

**`Default Value`**

<code>['', '.', '-', ';', '|']</code>

#### Defined in

[index.ts:87](https://github.com/alexzel/bad-words-next/blob/4642b63/src/index.ts#L87)

___

### specialChars

• `Optional` **specialChars**: `RegExp`

Special chars to allow on start and/or end of a word

**`Default Value`**

<code>/\d|[!@#$%^&*()[\\];:'",.?\\-_=+~`|]|a|(?:the)|(?:el)|(?:la)/</code>

#### Defined in

[index.ts:81](https://github.com/alexzel/bad-words-next/blob/4642b63/src/index.ts#L81)
