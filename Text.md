Used to specify the text to set (and how) in a [[typeset]] struct.

Must specify one of: entry/index, position/size, position/entry, or box

# Keys
## font
Optional. Font to use, by name. (default: font0)

## text
Text to write.

## dimensions
[width,height] dimensions of the entire image (pixels).

## entry
Optional. [width,height] dimensions of each entry (pixels).

## index
Optional. Index via entry/dimensions info in LRUD order.

## position
[x,y] location to draw section. Will use size or entry for width/height, depending on what's available.

## size
[width,height] of section.

## box
[x,y,width,height]

## align
Optional. [horizontal,vertical] alignment of text within entry dimensions. (default: [left,top])
Horizontal can be **left**, **center**, or **right**.
Vertical can be **top**, **middle**, or **bottom**.

## paddingleft
Optional. Padding on the left (move text right this many pixels, after justification). (default: 0)

## paddingright
Optional. Padding on the right. (default: 0)

## paddingtop
Optional. Padding on the top. (default: 0)

## paddingbottom
Optional. Padding on the bottom. (default: 0)

## padding
Optional. [left,right,top,bottom] (default: [0,0,0,0])

## import
Optional. Must be true to import. (default: true)

## bg
Optional. Background color. (default: white)

## 
[[Transformations]] apply to this struct.