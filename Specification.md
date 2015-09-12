
_Note that this is not necessarily what is implemented but what the system seeks to implement. For the time being this is fairly informal and will not be given a version number until the foundation is complete._

Much of this document is written for the en-US version of the implementation. Other languages should be provided in translations of this page.

# Principles #
RPL or Resource Replacement Language is a descriptive language meant to describe complex, generally packed data structures. It is meant to ascribe computationally useful meaning to this data so that it can be, for instance, translated into a presentable format.

If you have ever reverse engineered a ROM or other complex multimedia object, you may have taken notes to aid you in doing so. For instance, that the current font is stored at a certain position and contains an alphabet in a certain order, perhaps that the text using this font is located in this area or perhaps you've uncovered the whole table file. Imagine those notes working for you to export the text and image in a readable form: as JSON or some sort of script file and a PNG. Imagine being able to then edit that PNG to have the characters for your language or simply being able to change the text as it sits there and then reimporting your changes just like that. If you take your notes in RPL, that's exactly what it intends to be.

RPL does more than this, though, as it allows you to programmatically work with the data if you wanted to. You can use it to read in data from your own or other people's binary formats and work with it in an object-oriented way. For instance, if one were to make something like PokeMMO which uses the resources of official Pokemon ROMs as its own, RPL might be a good fit for such a project. It would allow you to verify that the user is using the correct ROM (or, of course, select from RPLs based on the ROM) and load its resources in a unified way. Once the proper RPL is selected, the client never has to know where the resources came from.

There are, of course, more uses than ROMs. For instance, one could use this system to manage custom archive formats for MMOs and other games. One could even use it in their own game for such a feat.

Many of you are probably familiar with C structures, so what's the difference here? You can fread and fwrite packed structures in C after all. The main difference is one of complexity. For example, C doesn't allow you to read in dynamically sized structures with one command where RPL does. RPL could do this with either an explicit length or even by just ceasing to read at a null terminator. RPL can link data across sections, such as the size of an archive's payload section being the sum of its contents' sizes. More importantly it can do much of this in very simple and sometimes transparent ways. C structures would also only cover the un/serializing and not exporting the files in standard formats which RPL makes a cakewalk.

So why not 010 Editor's Binary Templates? These are actually quite similar and I only have a surface-level familiarity with them. Functionally they are very similar though there seems to be a difference in goals: RPL is primarily focused on transport of data (ie. exporting to usable formats and importing back into the binary) while Binary Templates are focused on editing data. (TODO: Deeper investigation) 010 Editor seems to rely more heavily on programming to do certain things, like to handle text encodings, whereas RPL favors a purely descriptive style. One thing Binary Templates do better is conditional formatting, where you can add inline if statements to conditionalize structuring on, for example, format version. RPL cannot do this in as simple of a way and would require another depth to the object access for each conditionalized section (in terms of reading/using the data) and a more complex format selection system that is too detailed for this section (in terms of constructing the RPL).

So why not use existing tools? There are many existing tools for simple binary modification, graphic browsing, format conversion, text searching & replacing, etc. My trouble with this is that they generally have poor configurability so I cannot use them for my specific project. Though even when I can this can be a complex multistep process. In able to actually import the new data, especially if it was a custom format for a certain game, I would end up writing a custom script to handle it which were generally brittle and were only for importing.

Though there are existing all-in-one tools for ROM hacking. Most of the projects are dead but certainly the tools are still useful? At least, why did I design RPL instead of extending one of these applications? There have been two tools with a similar goal that I know of: [ROMulan](https://web.archive.org/web/20110302014314/http://stealth.hapisan.com/ROMulan/) and [The Console Tool](http://llref.emutalk.net/projects/ctool/). ROMulan is dead but it provided a console or BASIC-like scripting language that allowed you to extract and reimport binary data and automatically allocate new space for resources larger than the originals. Low Lines's TCT is stale as of 2012 but received a lot of support. It features a GUI that allows browsing certain types of ROMs as archives and viewing and editing their contents including sprites, models, and so forth. It can also function as a hex editor for other cases and features plugin support (I think?) for enhancing its abilities. It's a very powerful and well-built tool but sadly is not open source, making it difficult to extend. There are plenty of other tools that do one thing really well like [Atlas](http://www.romhacking.net/utilities/224/) or [Tinke](https://github.com/pleonex/tinke) as well which are great but a lot of these types of tools don't support smaller consoles like the Pokemon mini, newer Tamagotchis, Adventure Vision, and so forth. I wanted something that would let me dive into a project with an unsupported console's game just as well as supported ones. Surely, consoles with their own libraries will be easier but I wanted it to still be relatively simple without having a library too. 

So finally, why not just write your own tool? Rolling your own script generally produces programs that are not robust, unhelpful when they fail, possibly only manage one transport (import -> bin or bin -> export, rather than both), and so forth. If you want to write methods to serialize, unserialize, export, and import this can be up to 4x the code required for one thing. Even at its most minimal amount of effort, this is a C struct that can be directly serialized and unserialized, library calls to export and import, and then the code that converts to and from what the C struct contains and what the library expects. Generally speaking this is a lot of work and it grows exponentially. With RPL through Imperial Exchange, however, you may do all of this - un/serialize, export, and import - with only writing one struct.

## How does it work? ##
The basic transport system works like this:

    Unserializing       Export
            \          /
         Bin -> Susp- -> Expo
         ary <- ended <- rted
             /   | ^   \
    Serializing  | |    Import
                 v |
             Application

The process of moving the binary data into usable, language-specific object structures is called _unserialization_. The reverse of this is, of course, _serialization_. These are essentially the fread and fwrite, respectively, to and from a C struct. Those language-specific object structures are what the diagram refers to as the data's _suspended state_. In this state an application using the RPL library can interact with the data. Finally, outputting the data to the file system as an individual, usably formatted file is called _exporting_. The reverse of this is _importing_. Any application may use the RPL library in any fashion, independent of the other transport options. It could import, do modifications, and export back out. It could unserialize, do modifications, and serialize the data back in directly. It could also generate data internally and simply serialize it to a binary or export it to a useful format.

One structure can handle all that? Yes! For example, here's the tile format for the Pokemon mini using only the generic graphics structure:

    graphic SomeTile {
        base: $003d44

        # Format:
        dimensions: [8, 8]
        pixel: 0bw
        read: DULR
    }

This describes a single graphic in the ROM at address 0x003d44. It is 8 by 8 pixels where each pixel is one bit each such that 0 is white and 1 is black. It writes (on export) and reads (on import) the pixels in this reading direction (Down -> Up, Left -> Right) such that the first pixel read (the MSB of the byte located at 0x003d44) represents the lower-left pixel in the final image:

    ^\  ^\  ^
    | \ | \ | ...
    |  `|  `|

The file would be exported to and imported from the current working directory as **SomeTile.png**. Thus in this small form you have just described everything you need to un/serialize, export, and import the image in question. This is hopefully a clean, pretty, readable, and notational form! Though RPL strives to be easy to write rather than easy to read, this should be readable if you're familiar with the struct type in question, _graphic_. If you aren't it should be trivial to look up at the command line.

In the vein of being easy to write, RPL doesn't want you copypasting things like formats! For multiple tiles you can do it like this, instead:

    static {
        # Format
        dimensions: [8, 8]
        pixel: 0bw
        read: DULR

        graphic SomeTile    { base: $003d44 }
        graphic AnotherTile { base: $003d4c }
    }

Which will export two tiles to the CWD, **SomeTile.png** and **AnotherTile.png**, from different locations in the ROM using the same format.

Linking data between sections of a RPL file is generally done with some sort of reference (see reference syntax for more details) which allows you to reference a named struct and a key within it. However, note that everything is structs, even values. The only hard distinction between the two is that values must have at least one data form (number, string, or list). Because of this, you can even reference properties of a value, like its serialized size (take a look at the value specifications for more information). The difference in referencing this is merely a difference of _@Struct.key_ vs. _@Struct.key.size_ as the former will actually generally assume the data (the only other option being a pointer but the difference is both meaningless and clear in context).

## Data storage & translation ##
There are multiple concepts of data representation that are distinct within each type and within the system otherwise. This section explains all of those concepts and terms.

Define
>This is what's written as the value of a key in the RPL file or in the basic constructor (parenthetical or list form, **not** the struct-like form) of a keystruct. This may be different from what the data returned is and may even be different from a set. Think of this like a class's constructor.

Get (or Retrieve)
>This is the generic way to read the data from a value. It retrieves the data value in its default or specified format. For instance: get number refers to getting the number form of this value even if the default is a string. This is not coercion. Only references can be retrieved as references.

Set
>This is the generic way to write the data to a value. It may be able to accept multiple forms of data but it should generally not be parsing or interpreting anything. The data set in this way should be the same data retrievable by get. This should be able to accept internal RPL objects as well as loose values.

Coerce
>Coercion can only happen between strings and numbers, not lists. If you are coercing something to a string, it can change a number into a string; and if you are coercing something into a number, it can attempt to change a string into a number. This is different from a value having multiple basic data types as these representations are not considered to have the same value.

Example: Within the _size_ type, "short" and 2 have the same value. Retrieving the string form of a size value may return "short" and if so, retrieving the number form of the same size value would return 2. However, normally, 2 and "2" do not have the same value but are rather alternate representations of the data which can be coerced into each other.

Convert
>Refers to type conversion in the sense of appropriating a certain type (usually a basic type) into a more definitive type as requested by a key's validation scheme. See Types section for more details.

Serialize
>As a verb it refers to the process of converting an internal representation of the data into a binary representation.
: As a noun, _serialized form_, refers to that binary representation of the data.
: Unserialize is the reverse of this process.

Export
>As a verb it refers to the process of converting an internal representation of the data into a standard (or otherwise usable) file format.
: As a noun it refers to those exported files.
: Import is the reverse of this process.

Stringify
>Converts an internal structure to a valid RPL syntax for that value. This is more or less what would be exported into a textual representation of the data such as a static RPL, JSON, or etc. Not all types must have this.

Parse
>Converts a stringified representation of this value back into an internal RPL object. This is distinct from Define in that it should only represent the value, much like Set. However this is distinct from Set in that it it must take in a string. Not all types must have this.

Reflect
>As a verb it indicates that a value is tethered to another value but provides a different outlook on the value. Given B reflects A, this means that when A changes, B must reflect the changes and vise versa. For instance, it may provide access to tokens within a parsed language while the data itself is considered to be the original text.
: As a noun, _reflection_, it refers to one such value that reflects its owner.

## Types ##
There are three basic types: string, numbers, and lists. All values should be able to become at least one of these types.

Interpreted types are those formations which are syntactic sugar for basic types, such as hexnums to numbers or ranges to lists. Not all seemingly custom syntaxes are such, though, and are rather conventions for types such as a + prefix for a _math_ value which is only a literal with concern to syntax.

Structs are given more complex types (though one can also define structs of the basic types). These are given explicit types as opposed to having syntactical designations (see struct syntax for more details). These types define what keys are available, what their types are, what their valid values are (if restricted), what their default value is (or the fact that it's required), what substructs are valid, and if it is serializable: how to un/serialize this struct (bin <-> internal), and how to export/import (internal <-> exports) the structure to usable/standard file types.

As stated keys define what their valid types are. They can accept more than one type. However, when they're offered a type they're not expecting, a conversion must be attempted. Type dominance order should be specified by what declares the key type. This is the order that should be attempted for conversion, such that if the most dominant type is invalid it will try the next and so on. _Dominantly expects_ means that the following type has the highest priority of the non-failing types.

### Syntactic values ###
Firstly: Define must expect syntactic (basic or interpreted) values as this is what the parser generally passes to them. If the key dominantly expects the basic type of the syntactic type that was passed, it should retain the type as-is without conversion. For instance, if the key expects a _number_ but a _hexnum_ was used, the key should contain a _hexnum_.

However, if a key dominantly expects an interpreted type and its basic type was passed, it should be converted to the interpreted type. For instance, if the key expects a _hexnum_ and a _number_ was passed, the key should contain a _hexnum_. Similarly, if a different interpreted type is passed, it should be converted.

If a key dominantly expects a non-syntactic type, it can convert the syntactic value passed if it is valid for this type. For instance, the _math_ type accepts both _string_s and _number_s. If a _number_ or _string_ is passed, the key will be of the _math_ type. The _math_ type parses strings as mathematical equations such that requesting the number will return its solution and accepts numbers as raw values. However, if the syntactic value passed is a _list_, the _math_ type would fail and the type check must attempt the next validation.

### References ###
When retrieving a value from a reference, before returning the value, it must first validate the value it intends to return in the same manner as a syntactic value would be validated. If the value is to be converted to anything, the conversion should be returned as the value. This is to say that references are lazily evaluated.

### Keystructs ###
These work similarly to references, however the system should be able to verify ahead of time what type this will be converted to at least if the key dominantly expects a syntactic type. Otherwise it can do verification lazily.

Keystructs are also limited to available types that can be declared. This works differently than it does for substructs. Although it does attempt to use types registered to the containing struct first, it will also attempt to use types registered globally.

## Hierarchy ##
Structs in RPL are allowed to exist both in the root and inside of other structs. Within structs there are two types of structs that can be created: substructs and keystructs. Of course each struct also contains regular keys with which to define its contents.

The hierarchy is intended to represent the unification of common values (such as the dimensions of several images) (depth, references), the directory structure of the exported files (depth, naming), and the order of the files in the binary (linear).

Although hierarchy is important to references, that information will be covered in the References section instead.

With regard to unification, key lookups must bubble up up to the top struct, using the nearest value as its own. However the value must be capable of being the requested type. If it is not, or if no ancestor has a key of the requested name, it must use the default value for this key if one is defined. If not, it may attempt to use the default values of parent structs, checking type as it did before. TODO: Flowchart

The _static_ struct (and its derivatives) has special handling in this regard. _static_ structs may be declared anywhere, even inside other structs that do not explicitly allow them (and in fact, they should not explicitly allow them). Their valid substructs must be inherited from their parent (if they are at the root then all structs are valid substructs, just as in the root) and should be, in fact, added directly to the parent as a child instead of adding the _static_ as a child. _static_ structs are never added as children. In this way, _static_s are intended for hierarchical manipulation.

Example:

    something Grandparent {
        static Parent {
            something Child {
                # ...
            }
        }
    }

_Grandparent_ has the child _Child_, _Parent_ has the child _Child_, _Child_ has the parent _Parent_, and _Parent_ has the parent _Grandparent_.

In order to represent the exported directory structure we resort to struct names. The complication with this system is with the fact that struct names (even substruct names) must be unique so one may also explicitly define file names in a struct. This makes the _file_ key somewhat more complex.

### _file_ key ###
For any struct that can have a file key, it must be defined in the following way.

The _file_ key should use the _path_ type for its value.

When defined, if the string begins with a slash, it is considered to be relative to the parent struct, otherwise it is considered to be relative to the CWD (or whatever was passed as this, if such an action is possible). If this struct is at the root and a slash is the first used character, it is considered to to be relative to the base RPL file's directory. Absolute file locations are not valid.

When retrieved, it must give the absolute file or folder location. It should begin at the requested struct. If it has a _file_ key defined, it will use that, otherwise it will use the struct name. If the _file_ key was relative to the parent struct or if it used the struct name, it should continue up to the parent struct and perform the same operation. Each parent represents a containing folder(s) of the requested struct which may be a file or a folder. If it is requested as a file and no extension is defined, it will attempt to retrieve the extension from the _ext_ key. If no _ext_ key is defined, it will attempt to use the default for the struct type, which should always define one. If nothing provides an extension, it is undefined behavior. Note that during this resolution, not all _file_ keys may be of the _path_ type (for instance, if it's defined in a _static_).

Example:

    static This {
        static IsA {
            file: /is/a
            exportable File {
                ext: png
            }
        }
    } # @File.file = ${CWD}/This/is/a/File.png

    static {
        # This struct does not have a folder name in any form, so it is disregarded for that check.
        # Graphics's file key must then be treated as the root struct in terms of the initial slash.
        blah: "hi"
        static Graphics {
            graphic SomeSprite {
                # ... maybe references @this.blah ...
            }
        }
    } # @SomeSprite.file = ${CWD}/Graphics/SomeSprite.png
    # Note that png is the default extension for graphics structs.

It should be recommended to RPL authors that they represent exports in this organized manner, particularly by defaulting to the struct names where possible. However, particularly with the unique struct names issue, it may not be wholly feasible, and these are the cases where the file keys are helpful. Even in these cases, though, it should be recommended to use a name that relates enough to the file or folder name to be easily identifiable.

### Binary order ###
Serializable structs must always define a key called _base_ which gives the location of the data in the binary. It must use the _address_ type. If there can be multiple base locations in the binary, it may represent this as keys named _base1_, _base2_, etc. _base_ should not redirect to any of these in this case, it should not be defined.

When defined, in a binary context, it can take a number or a number and an indicator of relativity. When only a number is given, the relativity indicator is assumed to be the beginning of the file. The other two indicators are the current location and the end of the file (in which case, the number given is treated as a negative). For more information on what the labels are, see the _address_ type definition.

When retrieved, it returns the absolute address in the context. If the key was not defined, it defaults to 0, relative to the current location. The current location is just after the end of the previous struct, reading top to bottom. Substructs contribute to the length of a struct. When the base of a struct needs to be determined, this younger sister asks its next older sister (the struct positioned directly above it, linearly, within the same depth) or its parent if it doesn't have an older sister what its end is, which is generally its base + its length. The younger sister then returns that end + its offset as its own address. If the very first struct is relative to the current location, it must also relative to the beginning of the file. If an older sister is not exportable, the next older sister must be asked instead, and so forth.

When asking for the end of a split binary struct, that struct should return the furthest end point. It may be possible to request different end points but for relative addresses requested by the RPL file structure it must request the general end.

### Text order ###
When dealing with a textual context (see more in Text and Bin section), the _base_ key (though still using the _address_ type) takes a string or a string and an indicator of relativity.

The string used is generally a selector of some sort, however its format differs based on the type of container. The syntax will be specified in the section for the container itself. The indicator of relativity can differ based on context as well, and may not always be available, but will generally either refer to the root of the context or the

When retrieved, if this address is relative to the root, it should return the selector as-is. If it was relative to the parent, it should concatenate the relevant selectors as appropriate for the format and return that in order to provide an absolute selector. This sort of concept could be applied to other forms of relativity as well, such as sibling relativity (eg. in CSS, combining relevant selectors with " + ").

## Internationalization ##
RPL should support any reasonable script and language. Unreasonable scripts refers to only really archaic or constructed ones with unreasonable demands. For instance, Lojban's quotations may be unfeasible and it is not given much priority since it is not a natural language.

Ideally, syntactic constructions should support natural ideologies surrounding the punctuation used. For instance, (though I'm not Japanese nor have I asked a native speaker about it) I've supported hyphens as traversal notation for references because the hyphen can also be pronounced as の "no", the possessive particle, in Japanese (eg. in phone numbers). However syntactic indicators should indeed always be some sort of symbol and not a letter class character.

There may be locality definitions (in a header struct) for certain features, such as dates, which can be incredibly ambiguous. These should be definable per feature (eg. date, time, ...) as well as generally by simply specifying a locale. Per-feature definitions supersede the general locale.

Since type names and key names have specific meanings tied to their implementations they should be translatable. The libraries themselves can be written in any language so there is no "default language", the i18n files will just key off of what the library implements. Imperial, then, should be able to take any RPL file and translate it into the reader's language and locale regardless of the author's.

i18n should also be able to translate errors, standard terms (eg. Defs), help contents, and so forth.

## Text and Bin ##
Some struct types create new data contexts from which their substructs are based. A struct that uses such a type is called the **container**. They can create both **binary contexts** and **textual contexts** which differentiate how their substructs address the data within them. Binary contexts are always addressed by the address, in bytes, within the context. The beginning of the context (not the container itself) has the address of 0.

The basic binary container type is _bin_. This is the type that the root implicitly uses. It provides access to raw binary data and is generally redundant. See the _bin_ section in Basic Structures for more information.

However, there is no basic textual container. Rather, there is a generic textual container called _markup_. See the _markup_ section in Standard Structures for more information.

There is a basic _context_ type which allows you to define a key, _context_, that refers to (or defines in-line) the relevant context. Using this type should not be encouraged and considered generally bad practice, however, it may be useful in some cases.

There are other binary containers that will generally deal with encryption and compression schemes. Whereas textual containers will generally deal with parsing object markup languages.

Containers have the ability to accept any struct as a substruct. All substructs within this container and all descendants therein regard the nearest parent container as if it were the root in terms of addressing (however, bubbling up key fetches and parental addressing must still be possible).

Containers do not necessarily need to have substructs in them. Textual contexts will generally be able to be exported and referenced as if the were _string_s and binary contexts as if they were _bin_s. However, exporting and importing will be off by default if a substruct exists.

All textual contexts should be able to define an encoding. The default, however, is not US-ASCII but rather "unencoded", which may make parsing difficult in cases where the encoding is not ASCII-compliant. Certain types may also be able to determine the encoding on their own and should do so if they can but only in the case of the encoding defaulting.

## References & Resolution ##
See the syntax section for the reference syntax. Here, we will be referring to the components of a reference: the struct, the keys, and indexes.

Libraries should not have to know they're dealing with references. When a reference is used, the value will not be validated against or recasted to the key's type and valid values until the value is requested.

One can reference only a struct, a key in a struct, or an index in a list. In few locations, referencing a struct may regard it as a reference to a struct. When referencing a key that contains a reference to a struct in this way, it is also considered to be a reference to a struct. You may only refer to keys when referring to a struct (keep in mind that all values are also structs).

When a value is retrieved from a struct, it uses what are called basic values. They map to the basic types: string, number, and list. Not all types will return a value for each basic type. Some structs may not return a value for any of them. However, all structs regarded as values (that is, things that can be stored in keys that are not references) will. Simply put, if a struct represents a string, fetching its string value will return that string. Therefore, when placing a reference to this struct in a key that has a _string_ type, this new key will have the value of that string.

Example:

    static A { thing: size (byte) }

    string String { data: @A.thing } # @String.data = "byte"
    number Number { data: @A.thing } # @Number.data = 1
    static Static {
        ref: @A.thing # @Static.ref is just a reference
        str: @String  # @Static.str = "byte"
    }
    number Number2 { data: @Static.ref } # @Number2.data = 1
    number Number3 { data: @Static.str } # Throws a type exception error; number type can't be a string

## Simple form ##
This is a "strict" style of representation. Things in this form are meant to be simple to remember, with no ambiguity. It may only contain the following [Unicode character classes](http://www.fileformat.info/info/unicode/category/index.htm): Letter, Lowercase; Letter, Other; Letter, Modifier (possibly); Number, Decimal (at the end only). However not everything in these classes are permitted, for instance only normal forms are permitted (ie. 0 is permitted but 𝟬 may not be unless it has the same meaning).

Simple forms should only be one word. It is best if the word is common but specific. If it is representing a concept that could easily inspire several words (for instance "upgrade" and "update") it is best that appropriate aliases be used so as to not leave the sister forms available for distinct meanings and subsequent confusion.

## Easy to write ##
RPL is intended to be easy to write which basically means that it has to be easy to remember. Although there should be ample help available for how to write it, it should also only take a very basic level of familiarity to get started. Part of this is relieved by enforcing simple form ('Was it underscores or camel case...?') and the other portion of it should be by using common, single-word terminology for keys and types and by associating alternative words and word forms with the same key names. This may extend to types but likely only in word forms rather than synonyms.

Much of what can be done to achieve this goal is locale-specific, so this section is only relevant to English-language locales.

At least if a key is able to take a list (and they should, if it makes sense), a key name should always alias its plural (or singular, if plural is the default). For instance, in the _RPL_ struct one can use _lib_ or _libs_ to refer to the _lib_ key, regardless of whether or not it's taking multiple values. However, if possible, it would be best for the i18n to choose the appropriate key name based on the contents when stringifying. Despite that, it really should not be anal about it, for example, _datum_ may be the singular of _data_ but _datum_ is not a remotely common word and should never be preferred.

Syntax should be easy to remember, practical, familiar, etc. Literals are sort of the exception to this rule since they have such restrictions but if one doesn't abuse them for general strings it should generally be okay and syntax highlighters can deal with alerting users to issues. Custom syntaxes (parsed out of literals or strings) should generally be discouraged, especially if RPL is up to the task, at least not exclusively. Similarly, lists that are used like arguments for a declaration should never have more than two arguments whose meaning relies on position. Both of these things can beget faulty recollection.

# RPL Syntax #
Syntax is written in pseudo-BNF with the following key information:
* // = RegEx
* (|) = option group
* \[] = optional
* \\# = Copying the same structure as the given index of an option group, 1-based, unless noted to be a backreference
* \* = 0 or more repeats
* "" = literal character
* ! = not
* WS = WhiteSpace (1 or more) (unless otherwise noted, this can include newlines)
* EOL = End of Line, so at least one newline or a comment

## Structural elements ##
* Comments
* Root
* Structs
* Keys
* Keystructs
* Lists
* Strings
* Refstrings
* Literals
* Numbers
* Hexnums
* Ranges
* References
* Concat

## Comments ##
Comments may be located anywhere except within a string, despite what other sections' wordings may imply.

The syntax is:

    "#" /.*$/

There is currently no multiline version planned, though there may be in the future. Comments should have whitespace between the # and the comment text.

## Root ##
The root is not a syntactical element but rather represents the file.

It can contain only structs, and as such is of the form:

    WS* struct WS* [EOL WS* struct WS*]*

## Structs ##
Structs represent sets of key-value pairs. Structs must have a type and body and may have a name.

Structs are of the form:

    type WS [name] WS* "{" WS* [body] WS* "}" WS* EOL

Please note that structs cannot be separated by a "," and _must_ be separated by an EOL.

_type_ must be in simple form.

_name_ may contain any letters or numbers; symbols and whitespace are not allowed.

The body can contain structs (called substructs), keys, and keystructs.

## Keys ##
Keys represent a single key-value pair.

The basic form is:

    key WS* ":" WS* value ("," | EOL)

_key_ has three syntactically valid forms, depending on context. The most common form is simple form. Otherwise it may also be a quoted string or a number (or hexnum) if the struct type allows these. These forms my be referred to as strkeys and numkeys. Each of these forms are considered distinct even if they seem to contain the same value (of course strkeys that only use different quote forms are considered the same keyname).

_value_ has the form:

    (keystruct | (list | string | literal | number | hexnum | range | reference) [concat \1]*)

However note that keystructs cannot be followed by a comma and rather must be followed by an EOL.

## Keystructs ##
Keystructs are struct-like definitions that come in the value slot of a key. They can be one of three forms.

Struct-like, key-value body:

    type WS* "{" body "}" WS* EOL

Value-like, define basic type:

    type WS* "(" (list | string | literal | number | hexnum | range | reference) [concat \1]* ")" WS* EOL

Value-like, define list basic type, parenthesis are optional:

    type WS* list WS* EOL

If one parenthesis is used, the matching one must also be used, as it will fall under the former syntax. Note that when not using parenthesis, concatenation is not allowed.

## Lists ##
Lists are ordered sequences of values.

Lists are of the form:

    "[" (list | string | literal | number | hexnum | range | reference) [concat \1] [("," | /$/) \1]* "]"

## Strings ##
Strings are quoted text. They may contain escape sequences. Text content obviously inherits the file encoding, however, byte escape sequences will render as literal bytes rather than encoded text. There are two major types of strings, what we will call single line and multiline.

Single line string format:

	LQUOTE (ESCAPE | !(RQUOTE | EOL)) RQUOTE

or:

	DASHQUOTE (ESCAPE) /$/

Note that this form will even eat commas and comments.

_ESCAPE_ format:

	"$" (/[0-9a-fA-F]{2}/ | "(" /[0-9a-fA-F]+/ ")" | [^0-9a-fA-F])

These group options represent, respectively: byte, unicode codepoint, special character.

Special characters can be any of the following:
* $ = literal "$"
* any quote character = literal quote character
* z = NULL, zero, $(0)
* n = newline, $(d)
* r = line feed, $(a)
* t = tab, $(9)

_LQUOTE_ and _RQUOTE_ are a pair defined by essentially any [valid quotation form](https://en.wikipedia.org/wiki/Quotation_mark#Summary_table_for_all_languages). _DASHQUOTE_ is a left-marker-only style of quoting that can be found in the same list.

A summary of quote pairs are as follows:

Double quote forms (English, Dutch, Afrikaans, German, etc) Lower closing (Hebrew)
>"" ““ “” ”” ”„ ‟‟ ‟”

Single quote forms
>'' ‘‘ ‘’ ’’ ’‘ ’‚ ‛‛ ‛’

CJK quotes
>『』 「」

Forms with lower opening (Albanian, Czech, etc)
>‚’ ‚‘ „“ „”

Guillemets (Russian, Finnish, Hungarian, etc)
>«» »« »» ‹› ›‹

Dash quotes (Polish, Greek, etc)
>– — ― --

Multiline string format, uses the backtick:

	(("`"+) (!\2)* \2) [WS* [EOL] WS* \1]*

These \2s are backreferences, requiring exact matches of the content.  
To explain, one may use any number of backticks to open a multiline string segment and the segment will not end until the same number of backticks are found in sequence. If another segment begins afterwards it is considered part of the same string (by concatenation) and its number of surrounding backticks is independent of other segments. The only things that may separate two segments such that the two segments will still be considered the same string are whitespace and comments.

## Refstrings ##
Any type of string, including multiline strings, may have an at sign (@) placed in front of the opening quote in order to make it a refstring. Note that for multiline strings, the first segment must have the at sign in order to be considered a refstring and for all subsequent segments the at sign is optional.

When defined, this type must extract all references from the string and hold onto them as actual references.

When retrieved, this type must return a string that contains the contents of the referenced values coerced into strings. Note that lists may not be coerced into strings, only numbers and strings can be.

When set, this type must attempt to match the string portions against the text in order to extract the contents where the references would be. It then must attempt to update the references with those contents in a reverse string coercive fashion such that numbers will be parsed appropriately. If a type conversion fails, or if the match fails, the system should throw an error.

## Literals ##
Literals are essentially unquoted strings. Due to this, they have many restrictions.

Literal format, where the actual content is in \1:

	WS* (!(QUOTE | "@" | "$") (ESCAPE | !("{" | "}" | "[" | "]" | "(" | ")" | "#" | ","))* !("@")) WS*

They may also not be able to be interpreted as numbers or ranges. You may not escape the forbidden characters in a literal.

## Numbers ##
Unsigned (?) integers:

	/[0-9]+/

## Hexnum ##
Unsigned (?) hexadecimal integers:

	"$" /[0-9a-fA-F]+/

## Ranges ##
Ranges are generated lists of numbers. There are multiple forms.

Inclusive sequence:

	(number | hexnum) ("~" | "-") (number | hexnum)

Example: `1-5 => [1, 2, 3, 4, 5]`

Repeated number:

	(number | hexnum) ("*") (number | hexnum)

Example: `2*4 => [2, 2, 2, 2]`

Count up from start, length amount (exclusive list):

	(number | hexnum) ("+") (number | hexnum)

Example: `4+2 => [4, 5]`

Count down from start, length amount (exclusive list):

	(number | hexnum) ("+-" | "±") (number | hexnum)

Example: `6+-3 => [6, 5, 4]`

## References ##
Refer to a struct or value somewhere. They all do the same thing, but there are multiple syntaxes. The first element in a reference is always a struct name and the remainder are key names.

The following WS do not include newlines.

For the following syntax, we define _INDEX_ as:

	"[" WS* (number | hexnum | reference) WS* "]"

When using a reference as an index here, it is assumed to be a number. When indexing at all, the struct or value is assumed to be a list.

We define _STRUCT_ as:

	(struct WS* [INDEX] | [INDEX] WS* struct)

And similarly _KEY_ as:

	(key WS* [INDEX] | [INDEX] WS* key)

Traditional syntax:

	"@" [LQ] WS* STRUCT [WS* ("." | "-" | "─" | "->") WS* KEY]* [RQ]

RTL syntax (maybe?):

	[LQ] [KEY WS* "<-" WS*]* STRUCT WS* [RQ] "@"

If LQ is used RQ must be used and vise versa. These can be either ( and ) or \[ and \] respectively.

Note that there is no way to reference a key that uses a quoted string or a number for its name, even if that name is a valid literal. However, the concept of using quotes after a traversal operator should be considered reserved.

## Concat ##
Concatenate two (or more) values into a list. Valid values are mentioned in above contexts where concat itself is valid. There are two concatenation operators: concat and cons.

Concat syntax:

	value ":" value

Concat makes a flat list of the values. Examples as follows:

    1:2           => [1, 2]
    [1, 2]:3      => [1, 2, 3]
    1:[2, 3]      => [1, 2, 3]
    [1, 2]:[3, 4] => [1, 2, 3, 4]

Cons syntax:

	value "::" value

Equivalent to \[lvalue]:rvalue

    1::2           => [1, 2]
    [1, 2]::3      => [[1, 2], 3]
    1::[2, 3]      => [1, 2, 3]
    [1, 2]::[3, 4] => [[1, 2], 3, 4]
    [1, 2]::3::4   => [[[1, 2], 3], 4]
    1:[2, 3]::4    => [[1, 2, 3], 4]
    1::[2, 3]:4    => [1, 2, 3, 4]

# Basic Structures #
These structures are what's basally necessary for RPL to function.

## _RPL_ ##
The "header" struct of a RPL file. Defines imported libraries, transcluded RPL files, and help text.

_RPL_ must implement the keys:
* lib: String of one library name, or a list of multiple library names, to be imported for use.
* include: String of one RPL filename, or a list of multiple filenames, to be included _at this point_.
    * Inclusion should work by first checking the CWD or the executing file's directory (if the path contains a slash prefix (see _path_)) and then any other folders indicated by the user or the environment.
* help: Provides the help string for the file that should say what the file is for and how it can be used. This may be a single string or the first string of a list. Every other entry is a two entry list of the form \[Command line definition, Help information for this definition].
    * It may be possible to do this with a keystruct too.

This struct is sort of meant as the header of a RPL file. It is one of two types that uses all uppercase letters and no future types may use such a form.

## _ROM_ ##
Performs verification and validation checks against the binary file you're reading from or writing to before doing so.

_ROM_ must implement the following keys:
* id: Checks given string against a ROM's ID. The location of the ID can be set by console libraries.
* name: Checks given string against a ROM's name. The location of the name can be set by console libraries.
* crc32: Verifies the file or a segment of the file matches the given CRC32. Valid values:
    * A single hexnum: Hashes entire file and compares it with this.
    * A list of form \[Checksum, Address]: Hashes file starting at the given Address until the end of the file and compares it with the Checksum.
    * A list of form \[Checksum, Address range(s)]: Hashes the given range (or ranges, concatenated) and compares against the given Checksum. Note that if this is a decreasing range it must hash that section backwards as indicated by the range.
    * A list containing one of the above forms for each entry: Verify each checksum.
* text: Verifies a segment of the file against the given string. It must check each character until the given string is expended. Takes either a list of form \[Text, Address] or a list of multiple such forms.
    * It should serialize the given string before comparing.

It is one of two types that uses all uppercase letters and no future types may use such a form.

Because _id_ and _name_ rely on the use of imported libraries, the _ROM_ struct should generally come after the _RPL_ struct in a RPL file.

## Numbers ##
All number types must implement the following keys:
* data: The actual number being stored. Required.
* bits: List of the bit values of the number, index 0 being the least significant bit. Contents reflect _data_ and length reflects _size_.
* size: Size of the serialized number. Default: 4 bytes
* sign: Can be either **signed** or **unsigned** (default).
* endian: Can be either **big** or **little** (default).

When serializing, an error should be generated if the number cannot fit in the given size.

Syntactic types:
* _number_: This is the basic number type. String form is a decimal number.
* _hexnum_: An interpreted number type. String form is a hexadecimal number with a dollar sign prefix.

## Strings ##
All string types must implement the following keys:
* data: The actual string being stored. Required.
* length: Length of the string in characters. Reflects _data_.
    * Setting this shorter will truncate the string and should produce a warning.
* size: Size of the serialize string. Default: unlimited
* encoding: The encoding of the serialized string. This may be a string with the name of a standard encoding or a reference to a _map_ struct.
* padding: What to pad the string with when it's too short. Default: $00
* align: How to align the string with regard to padding. Can be **left** (default), **center**, **rcenter**, or **right**.
* padside: Opposite ideology of _align_. Reflects _align_. Can be **left** (align = right), **both** (align = center), **lboth** (align = rcenter), or **right** (align = left) (default).

When serializing, a warning should be generated if the string cannot fit in the target size. An error should be generated if the encoding is invalid, though _map_ structs should handle their own error generation in the case of using one.

Syntactic types:
* _string_: This is the basic string type. String form should be the string with the most appropriate quote form chosen (ie. attempt primary for locale, then attempt secondary for locale, then start escaping things).
* _literal_: Unquoted string. String form should attempt to write it as a literal but if any illegal characters exist in the data then it must quote it in the same way as _string_.
* _refstr_: String with embedded references. String form is like _string_ but with an at sign prefix.

Note that multistring is not a type but rather only syntactic sugar.

### _path_ ###
All paths are considered relative. The basing should be something that the user of the value cares about rather than this value itself.

When defined/set, must use either "/" or "\" as the path separator and "." as the extension separator but only the last occurrence within the final element, assuming it is not the first or last character of the final element. The struct should store whether or not there was an initial slash. TODO: Should this store the presence of a trailing slash as well?

When retrieved, it will return the path as defined but using your system's path and extension separators.

_path_ must implement the following additional keys:
* path: A list of the form \[folders, ..., file]. Reflects _data_. Note that the last element is not necessarily a file.
* ext: The file extension as a string. Reflects _data_. If there is no extension, this should be an empty string. Default is an empty string.
* open: Boolean; whether or not there was an opening slash.

## Lists ##
All list types must implement the following keys:
* data: The literal list data. Required.
* length: (RO) The length of the list. Reflects _data_

Syntactic types:
* _list_: This is the basic list type.
* _range_: This is an interpreted list type, look at the range syntax section for more information.

### _list_ ###
In all possible string forms, we are presenting a list of the strings forms of its contents, separated by a separator, and surrounded by square brackets. Pretty printing options might include:
* Same-line opening vs. own-line opening
* Separator options: / *, *|\n/
* Newline after certain line length or certain number of elements
    * With or without trailing comma
    * Whether or not to split a single element over multiple lines (?) (This may be better handled by each element)
* Trailing comma for last element or not
* Same-line ending vs. own-line ending

### _range_ ###
Represents a predictable list of _number_s or _hexnum_s. If one side of a range is a _hexnum_ and the other is not, _number_ should be preferred except for the one _hexnum_ element.

_range_ must implement the following additional keys:
* start: The start value of the range. This does not imply the smallest value of a range. Required. Reflects _data_.
* end: The end (last) value of the range. This does not imply the largest value of a range. Required. Reflects _data_.
* end1: The end (last) value of the range + 1 (if increasing range) or - 1 (if decreasing range). Reflects _end_
* difference: (RO) The positive difference between the start and end values. Reflects _start_ and _end_
* difference1: (RO) The positive difference between the start and end1 values. Reflects _start_ and _end1_

Examples for the different types of ranges:

    1~5 = { data: [1, 2, 3, 4, 5], length: 5, start: 1, end: 5, end1: 6, difference: 4, difference1: 5 }
    2*3 = { data: [2, 2, 2], length: 3, start: 2, end: 2, end1: 3, difference: 0, difference1: 1 }
    4+3 = { data: [4, 5, 6], length: 3, start: 4, end: 6, end1: 7, difference: 2, difference1: 3 }
    4+-3 = { data: [4, 3, 2], length: 3, start: 4, end: 2, end1: 1, difference: 2, difference1: 3 }

## _bool_ ##
Represents truthiness and a little more.

_bool_ must implement the following keys:
* data: Actual truth value. Required.
* true: True if this is true and false if this is false (ie. normal case). Reflects _data_.
* false: True if this is false and false if this is true (ie. "not"/inverse case). Reflects _data_.

When defined/set, it must be able to accept the following values (case insensitive):
* true: 1, "1", and "true" (always) and "on" and "yes" (English locale)
* false: 0, "0", and "false" (always) and "off" and "no" (English locale)
* undefined: "undefined" (always) and "undef", "null", "unknown", "none" (English locale)

When retrieved internally, it should return the native true, false, and undefined (None, null, whatever) values.

When retrieved as a string, it must return "true", "false", or "undefined".

When retrieved as a number, it must return 1 (for true) or 0 (for false). If it is undefined, it should generate an error.

## _size_ ##
Represents sizes in bytes and bits making use of familiar C number types and SI conventions.

_size_ must define the keys:
* data: The actual data. Required.
* bytes: The number of bytes. Reflects _data_.
* bits: The size in bits. Reflects _data_.
* remainder: The number of bits not counted in bytes. Reflects _data_.
* mask: The bitmask version of remainder such that a remainder of 1 = 0x80. Reflects _remainder_.

When defined/set, it must accept the following values (full words are case-insensitive):
* "byte" = 1 byte
* "short" = 2 bytes
* "long" = 4 bytes
* "double" = 8 bytes
* # = # bytes
* "# b" (always) "# bit" or "# bits" (English locale) = # bits
* "# B" (always) "# byte" or "# bytes" (English locale) = # bytes
* "#.%", "#.% B" (always) "#.% byte" or "#.% bytes" (English locale) = # bytes and % (0-7) bits
* "# Xb" (always) = # XXbits (thousands scale)
* "# Xib" (always) "# XXbits" (English locale) = # XXbits (1024 scale)
* "# XB" (always) = # XXbytes (thousands scale)
* "# XiB" (always) "# XXbytes" (English locale) = # XXbytes (1024 scale)

Passing a string with only a number should generate an error regarding missing units.

The X and XX above are standing in place of short and full SI prefixes. The _size_ type can only use positive power prefixes. In the SI unit cases with prefixes, it may be possible to use float values as the #.

SI scaling units that should be supported (X, XX: power, where the power is in # * scale ^ power):
* k or K, kilo: 1
* M, mega: 2
* G, giga: 2
* T, tera: 2

When retrieved as a number, it must return the number of bytes, rounded up.

When retrieved as a string, it should return the original string, if it was defined as a string. Otherwise it should return the "# bytes" (or whatever the locale's default is) form.

When stringified, it should prefer named equalities, then appropriate (eg. consider plurality) long-form locale defaults of the highest SI it can.

## _static_ ##
This struct stores arbitrary data, much like a JSON object. It allows for the use of quote strings as keynames. Unless specified otherwise (with keystructs) all its keys are syntactic types. _static_ and all derivative types (collectively called _statics_) have the special ability to be declared as a substruct of any type and contain any substruct the parent allows. See Hierarchy section for more details on how this works.

Note that although it stores values in its keys as syntactic types, they must be recasted if inherited by substructs, so one does not need to do the casting explicitly.

# Standard Structures #
These are structures that must be implemented by the standard library. They should be implemented such that one can import all of the by importing "std" or one may import specific ones by importing "std.TYPE"

TODO: Generic data types: _data_, _graphic_, _asm_, _markup_, _model_, _sound_

TODO: Binary contexts: _compression_, _encryption_, _base64_

TODO: Text contexts, object notation: _xml_, _json_, _yaml_, _rpl_

TODO: Text contexts, tables: _csv_

TODO: Text contexts, formatted text: _rtf_

TODO: Text contexts, other: _html_

## _math_ ##
Represents a mathematical expression. It can contain numbers, operators, and references. However, users should be advised to ensure that there is only one reference that is considered an unknown when importing.

_math_ must define the following keys:
* data: The actual data. Required.

When defined, it must interpret the given string as the mathematical equation given the operators and syntax listed below. It must also allow for references without using refstr type. Note that using refstr type would ignore references as they're used in the set operation.

It must support the following operators with this Order of Operations. Ones listed in the same bullet have the same precedence:
* Parenthetical groupings: ()
* Power: **
* Multiplication, integer division, modulo: * / %
* Addition and subtraction: + -
* Bitshifting (unsigned): &lt;&lt; &gt;&gt;
* Bitwise and: &
* Bitwise xor: ^
* Bitwise or: |

There are two unary operators that work only when there is no left-hand value. They are positive (no operation) and negative: + -

For example: 1 + 1 is the addition operator whereas 1 - +1 is the subtraction operator and the positive operator.

One must be able to represent numbers in alternate bases with the following formations (where # is the number portion):
* Hexadecimal: $$# or 0x#
* Octal: 0# or 0o#
* Binary: %# (Note you must resolve conflicts with modulo) or 0b#
* Generally: #\_base (eg. 10\_3 = 3)

When set, it must set the given a number that represents the result of the equation. If there exists a reference pointing to an uninitialized value, it must then solve the equation for that value and set it on the reference. If there is more than one such reference or if it would use lossy operations to solve it it must generate an appropriate error.

When retrieved as a number, it must return the result of the equation.

## _map_ ##
This is a struct that translates (maps) serialized (packed) encodings into useful values. A struct of this type may be referenced by, for instance, _string_._encoding_ or as the type in one of _data_'s keys.

_map_ must implement the following keys:
* _mapping_: (WO) Takes a keystruct of type _mapping_ which allows strkeys and numkeys. Reflects onto _packed_ and _unpacked_.
* _packed_: A list or string that represents packed side of the mapping, ordered such that the index here links to the same index in _unpacked_. Required.
* _unpacked_: A list or string that represents the unpacked side of the mapping, just as _packed_. Required.
* _unmapped_: What to do when it tries to map a value that is not present in the relevant list. May be any of the following:
    * "except": Generate an error about it. (default)
    * "add": Pass the value through as-is (ie. translate it to itself).
    * "drop": Ignore the value.
* _cast_: A string containing the name of the type to cast unpacked values to, for instance in extending a custom encoding already implemented by a library. Default: don't cast.
    * When defined, if _string_ and/or _number_ is not the same value, this should generate an exception.
    * When set, set _string_ and _number_ to this value.
    * When retrieved, return the type name only if _string_ and _number_ have the same value. 
* _string_: The type to cast unpacked strings to specifically. Default: don't cast.
* _number_: The type to cast unpacked numbers to specifically. Default: don't cast.
* _data_: Set one data value, list or string, to map. Generally going to be a reference if used at all.
    * When retrieved, it must return the "unpacked" value as if it were "packed"
    * When set, it must translate the "unpacked" value to a "packed" form before storage.

Valid substructs (?): string, list

In most cases a _map_ struct acts more like a type than a struct or value but it can be used as a value  by utilizing the _data_ key. However, using it like a type should generally be the encouraged practice.

# Testing library #
Implements types and whatnot that are really only useful for testing the implementation.

## _iostatic_ ##
This is much like _static_ except that it offers static data that differs based on whether the RPL is being used for importing or exporting. This should mainly only be used for testing purposes.

When defined, keys take a two element lists of the form: \[Value when importing, Value when exporting]

Setting is undefined.

When retrieved, the appropriate value must be returned. If it is not explicit whether the user is importing or exporting, the system should generate an error as the user should not be using this struct in such cases.
