Intended to contain a map of tiles that are related or form one image or something. **tilemap3** is an alias of this.

# Keys
## base
Base address of the tilemap in the ROM. Used for tile/s.

## base1
Base of first set of tiles. Used for tile3/s

## base2
Base of second set of tiles (these are composited to make gray). Used for tile3/s

## file
File to export graphics to/import graphics from.

## dimensions
[Width,Height] in number of sprites.

## map
Uniheritable. List of tiles by ID, shorthand for lots of tile structs. You can use x to draw a black square, eg: [0,1,2,x,5,6,10] or i to skip over the tile entirely.

## white
Optional. Define the white value. (Default: white)

## black
Optional. Define the black value. (Default: black)

## gray
Optional. Define the gray value. (Default: gray)

## invert
Optional. invert the colours. (Default: false)

## export
Optional. Export this section from the ROM. (Default: true)

## import
Optional. Import this section into the ROM. (Default: true)

## 
[[Transformations]] apply to this struct.

# Substructs
* [[Tile|Pokemon mini.tile]]
* [[Tiles|Pokemon mini.tile]]
* [[Tile3|Pokemon mini.tile3]]
* [[Tile3s|Pokemon mini.tile3]]