A substruct of [[font]] or [[charset]] meant to describe a single character's entry in the font.

Must use either box or position/size, will prefer position/size if both are given.

# Keys
## c
The character represented.

## box
[x,y,width,height] on the font image.

## position
[x,y] on the font image.

## size
[width,height] on the font image.

## base
Optional. Baseline of the letters, used for `font { vertical: base }` (in pixels, 0 being the top of the char) (default: height of character)