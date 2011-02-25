Intended for handling arbitrary data.

# Basic value
The data it references.

# Keys
## base
Base address of the data in the ROM

## format
Format of output. Each entry is a list of a string and a number or just a string. You can have format set to one of these, or a list of these with any amount of sublists. The string is the data type and the number is the data size.

## file
Filename to get data from. Can be a .bin file for binary data, .txt for string data, or .rpl for descriptor style marked up data. The .rpl should only contain the data to insert.

## times
Optional. Times to read (ie. number of entries). (default: 1)

## export
Optional. Must be true to export. (default: true)

## import
Optional. Must be true to import. (default: true)

## pretty
Optional. If true, will format a .rpl file with tabs and newlines inside lists (default: false)

## endian
Optional. Set the endianess of numbers, either "big" or "little" (default: "little")

## pad
Optional. Set the pad character (for strings that are too short). (default: "$00")

## padleft
Optional. Pad on the left instead of the right. (default: false)

## comment
Optional. Comment to add to the top of the file. Only works with txt and rpl.