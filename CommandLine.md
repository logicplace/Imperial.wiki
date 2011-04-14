Use --help flag to view the help from the command line.

Thanks to the clargs lib, interfacing with the command line is very standardized. You may use -- or / as the prefix for full name flags, and - as the prefix for one character names. You pass arguments in the order given, directly after the flag section. So for a full name you'd do `--flag arg1`, and for multiple short names you'd do (where b and c each have an arg): `-abc barg carg`.

Well I would copypasta the help but git wiki's block elements aren't working. :|

The only one that really needs explaining is `--define`. You pass the name and then the value, and the value can optionally be typecasted (defaults to string if typecasting is omitted).

Use `-d file disfile.bin` to define the value of file as the string `disfile.bin`  
If you want to cast it your data to be a number, use `-d base 101234:number`  
Currently the only supported types are string, number, and custom types.

To reference this data in your rpl, [[reference]] the virtual struct `Defs` with the key name of what you passed above. For instance `@Defs.file` or `@Defs.base`