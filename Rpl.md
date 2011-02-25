RPL is short for Replacement, as it is meant to describe resource replacements.

There are two basic concepts of RPL, structs and keys.

Keys identify data by name, and they can only go in structs.

Structs denote the master type of the data, optionally name this instance, and may be used in the root or in other structs.

The syntax is:
    _TYPE_ _NAME_ {
        _key_: _data_
    }

_TYPE_ is the struct type. It can be one of the [[standard|Standard]] types or from the module you're using. Note that all types will be all lowercase as a stylistic standard.

_NAME_ is the struct name. If you ever must [[reference|Reference]] this instance, you will do it by this name. However, the name is not required. If the name is omitted, it will be automatically named by a combination of its type and a 0-based index of which occurrence of this type of struct it is in the document.

_key_ is the key name. It may only be lowercase letters, optionally followed by numbers. However, these are defined by the struct type, and you may only use ones that struct allows. If you omit a key, it will bubble up to the top struct until it finds a value for that key name. If none is found it will use the default value for the first entry it finds that has a default.

_data_ is the data associated with the given key name. What type of data this can be is based on what key it's for.

# Basic data types
Internally, there are only a few basic data types.

* [[Number]]
* [[String]]
* [[List]]

# Interpreted basic data types
These are types that are used in the RPL by the writer, but are regarded as a different type in the system

* [[Hexnum]] - Regarded as number
* [[Range]] - Regarded as list
* [[Reference]] - Regarded as the type it references

# Standard data types
* [[Color]]

For other types, see the respective modules.

Also see the [[symbols|Symbols]].