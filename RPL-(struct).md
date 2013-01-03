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

[[Category:RPL]] [[Category:Struct]]