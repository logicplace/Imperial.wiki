Used for setting text into an image dynamically. Note that typesetting only works on importing.

Using both types of paddings will use the sums of both.

Left/right padding and top/bottom padding cancel each other out.

# Keys
## font
Optional. Font to use, by name. (default: font0)

## file
Image file to draw to.

## dimensions
[width,height] dimensions of the entire image (pixels).

## entry
Optional. [width,height] dimensions of each entry (pixels).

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

# Substructs
* [[Text]]