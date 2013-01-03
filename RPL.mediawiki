= What is it? =
RPL stands for '''R'''esource '''R'''e'''pl'''acement (I used the R twice, deal with it). It is meant to be a language that describes binaries in human-readable terms. Imperial uses RPL files to transfer data between its serialized and unserialized forms. For other applications, RPL files allow them to read binaries easily.

= What does it look like? =
RPL is a structured key-value system. This means it is not code in and of itself, and will never support anything too progmatic. I kind of think of it like a spreadsheet where the data isn't in the cells. However, it looks more like the bastard child of C structs and JSON. The basic form is as follows:
<pre>structtype StructName {
	key: value
	substructtype SubStructName {
		subkey: subvalue
	}
}</pre>
* Struct types are always lower-case (there are two exceptions), and typically only letters.
* Struct names are optional and may be whatever you wish that would allow it to be considered a [[#literal|literal]] with the caveats that it must not contain spaces or periods. The convention is for it to begin with a capital letter and be camel cased, however.
* Keys must be lower case letters, optionally followed by numbers. Numbers are not allowed mid-name, and no other characters are allowed. I made this so strict so that they would be easier to remember, and users won't have to remember various conventions (eg. casing, word separation, etc) for different libraries. Allowed keys are specific to the given struct type. Each key may only be defined once per struct.
* At the parsing level, values can be interpreted in only a few ways, but more types exist. The concept in RPL is that there are only three basic types of data: strings, numbers, and lists. Everything else is based off of these. Keys define what type of data they take, and the data input will be cast to that type (if it is not a basic type).
* The end-of-line marker is either a newline or a comma. A trailing comma is fine. Therefore, you may also separate entries as follows:
<pre>static {
	key1: 1, key2: 2
}</pre>

= Commenting =
Use a crosshatch to prefix a comment:
<pre>data # Comment</pre>
Comments end at the end of the line, and there are no multi-line comments.

= Basic types =
If you are familiar with programming, you are likely familiar with the basic types of data. [[#string|Strings]] are text, [[#number|numbers]] are numbers, and [[#list|lists]] are sequences of data.

== string ==
Although there are multitudes of different types of strings, at its basic level, they are all intended to represent written language. RPL's string type intends to take this at its fundamental level. Strings in RPL are inherently UTF-8 strings, but they can also store binary data if necessary.

The standard representation for strings is a double or single quoted string, like so:
<pre>"double quoted string"
'single quoted string'</pre>

To use the same quote within a string, you must enter it as you would any hex escape:
<pre>"this --> $22 <-- is a double quote"
'this --> $27 <-- is a single quote'</pre>

The only special escape sequence currently is for the dollar sign itself. Using $$ will print a single dollar sign.

Also, there is what's called a multi-line string, and though it has a different syntax, it is in fact simply a string. The use is that it may span multiple lines, and also automatically concatenate with sequential multi-line strings. For instance:
<pre>	`abcd`
	`efgh`</pre>
Reads as "abcdefgh"
<pre>	`abcd
	efgh`</pre>
Includes the newline and tab, reading as "abcd$0a	efgh"

== number ==
Numbers are fairly self explanatory, but do note they are real, whole numbers only. Most systems will not deal in floats and most certainly not in any standard way, so it would be difficult to implement generically. Entering a number is as expected, simply numbers; no commas, no decimal points.

== list ==
For those not familiar with programming, lists may be a little complicated to visualize. But compared to the other sequencing types out there, they're not so bad, trust me! Essentially, they're just lists. Like shopping lists, checklists, to-do lists. You list things in a certain order, each entry has meaning. Each entry can be a different thing, whether it's a string, number, or even another list! Lists are simple to define. They follow the same end-of-line principles as the rest of RPL, and they are denoted by surrounding brackets.
<pre>[1, 2, 3, "one", "two", "four", [
	`SUB LISTSSSSS`
	`SSSSSSSSSSSSS`
	`SSSSSSSSSSSSS`
	"Also something else"
	22
]]</pre>
Let's take this a step at a time. Firstly, there is only one overall list, which contains seven entries. The first three entries are numbers: 1, 2, and 3. The next three entries are strings: "one", "two", and "four". And the final entry is another list. This second list contains three elements. That may seem surprising at first, but remember the first entry is a multi-line string, therefore the first three lines are read as one string: "SUB LISTSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSS". Now you may note there's no comma following that, which is fine! Entries can be separated by line-breaks as well. The multi-line string will only concatenate with other multi-line strings, not regular ones, so "Also something else" is the second entry of this list. The final entry is the number 22. Then we close both lists with their matching brackets.

= Interpreted types =
The other types the parser can interpret directly are [[#literal|literals]], [[#hexnum|hexnums]], and [[#range|ranges]].

== literal ==
These are essentially unquoted strings. Because of this, they have rather severe limitations. They may not contain any of the following characters: '''<nowiki>{}[],$@"#'</nowiki>''', newlines, or linefeeds. They must also not look like a [[#range|range]] or number. Any preceding or trailing whitespace is ignored. They are allowed to contain spaces, and anything else not mentioned.

== hexnum ==
Short for hexadecimal number, this does as its name implies. Hexnums are prefixed by a dollar sign:
<pre>$120a3b</pre>

== range ==
Ranges are derived from lists, intended to represent predictable sequences of numbers. For sake of explanation I'll refer to range commands, which are the segments that instruct the number generation. Therefore, ranges are sequences of commands separated by colons. Numbers in commands can either be decimal or [[#hexnum|hexnums]]. Ranges support the following commands:
* A single, lower-case letter. This is a literal and not a number, but is useful sometimes.
* #-# - Range, generating an inclusive list starting at the first number and ending at the second.
* #*# - Repetition, repeating the first number as many times as stated by the second number.
* #+# - Relative range (positive), exclusive range from the first number to the sum of the two numbers.
* #~# - Relative range (negative), exclusive range from the first number to the difference of the two numbers.
<pre>range: 1:$a:a:1-5:2*4:4+2:5~3
list: [
	1
	$a
	a
	1, 2, 3, 4, 5
	2, 2, 2, 2,
	4, 5
	5, 4, 3
]</pre>

= Basic structs =
There are a few base-level structs: [[#RPL|RPL]], [[#ROM|ROM]], [[#static|static]].

== RPL ==
This struct handles things relevant to the RPL file itself. That is, library imports, inclusion of other RPL files, and defining the help content.

=== lib ===
* This key is optional.
* '''libs''' is an alias for this.
May be the name of the library, or a list of library names. This will import said libraries, making their structs available for use ''after'' this RPL struct.
<pre>RPL { lib: std }          # Import only the std library.
RPL { libs: [std, test] } # Import both std and test libraries.</pre>

=== include ===
* This key is optional.
* '''includes''' is an alias for this.
Includes a RPL by filename, relative to the current executing directory or otherwise the paths contained in RPL_INCLUDE_PATH (separated by semicolons). It includes these in order directly after this RPL struct, and things from such inclusions may be referenced after that point. Adding the extension .rpl is appreciated but not necessary.
<pre>RPL { include: something.rpl }              # Include something.
RPL { includes: [something.rpl, else.rpl] } # Include two things.</pre>

=== help ===
* This key is optional.
Define the help for this file. May either be just the help string, or a list contain the help string and a list of help strings for Defs. See [https://github.com/logicplace/Imperial/blob/master/tests/rpls/defs.rpl this] for an example. You may run the local version with '''./imperial.py --help tests/rpls/defs.rpl''' but it will print (eventually):
<pre>Defs test file.
Usage: ./imperial.py --run tests/rpls/defs.rpl -dstr STRING [-ddefaulted STRING]

optional arguments:
  -h, --help            show this help message and exit
  -dstr DSTR            First string to write.
  -ddefaulted DDEFAULTED
                        Second string to write. (default: hi)</pre>

== ROM ==
This struct is for performing verifications on the ROM file you're modifying to ensure that it is the correct version. When using system libraries, you may use the id and name keys for very simple verifications. There are also the crc32 and text keys for more generic and stringent verification.

=== id ===
* This key is optional.

=== name ===
* This key is optional.

=== crc32 ===
* This key is optional.
Perform a CRC32 checksum over the data. There are two forms. With just the checksum, it will check the entire file. Otherwise you can give the address to check from a certain address with [checksum, address] or a certain address range by using a range type in the address field: [checksum, addr1-addr2]. This of course the full absurdities the range type has to offer. To explicitly state a travelling from the beginning or the end, you may use the token b or e, respectively. These may only be on either end of the range. In that respect, b:e is the default range. Subsequently you may also checksum a file backwards with e:b. For a range to a specific address, you may use b:addr, since single letters may only be alone.

See [https://github.com/logicplace/Imperial/blob/master/tests/rpls/rom.rpl this] for an example.

=== text ===
* This key is optional.
Using the form [text, address] check the given text against the data specified at address. This can be used to check binary as well, by simply using hex escapes in the string.

See [https://github.com/logicplace/Imperial/blob/master/tests/rpls/rom.rpl this] for an example.

== static ==
This is a struct that allows any key and has no function in itself. Data places here may simply be referenced.

The static by the name of '''Defs''' has a special function in that its contents can be overwritten by the command line.

See [https://github.com/logicplace/Imperial/blob/master/tests/rpls/defs.rpl this] for an example.

= See also =
* [[Reference]]

[[Category:RPL]]