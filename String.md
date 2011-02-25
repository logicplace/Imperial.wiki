Strings represent text. UTF-8 is supported.

There are two ways to represent strings. What are called **literals**, and also specifically denoted strings.

A literal is just the text, no special syntax or anything. The limitations are that:

* Cannot start or end with spacing.
* Cannot start with a [
* Cannot contain a , or #
* Cannot be entirely numbers, hyphens, or colons
* Cannot be a [[symbol|symbols]]
* Cannot be empty

Alternatively, to specifically denote usage of a string, you may start and end the string with double quotes.

Either way you do it, you may use hex chars via the syntax `$XX` and of course `$$` to use a literal dollar sign.

For quick reference:

* newline is $0a
* double quote is $22

Note: Hex letters can be either upper or lower case.