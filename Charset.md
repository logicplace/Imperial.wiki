Meant to either define the character set and formating of a simple [[font]], or be the parent for a more complex description.

If being used on its own, you must define all the non-optional keys. Otherwise, it's not recommended to define set, and the other non-optional keys become optional.

# Keys
## set
Character set that is in this font. (default: " !"#$%&'()\*+,-./0123456789:;<=>?@ABCDEFGHIJKLMNOPQRSTUVWXYZ[\\]&#94;\_\`abcdefghijklmnopqrstuvwxyz{|}~")

## dimensions
Dimensions of each character.

## spacing
Optional. Space between each character in the image. (default: 0)

## start
Optional. [x,y] starting position of the first char. (default: [0,0])

## base
Optional. Baseline of the letters, used for `font { vertical: base }` (in pixels, 0 being the top of the char) (default: height of character)

# Substructs
* [[Chars]]
* [[Char]]