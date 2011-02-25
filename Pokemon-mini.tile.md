Defines a tile or set of tiles to be managed. **tiles** is an alias of this. Can be a substruct of [[tilemap|Pokemon-mini.tilemap]].

# Keys
## position
Position in graphic as [X,Y].

## index
Optional. Position in ROM, 0 based, linear (Default: 0)

## dir
Optional. Reading direction for mapping positions to indexes (Default: LRUD)  
Possible values are: LRUD, LRDU, RLUD, RLDU, UDLR, UDRL, DULR, DURL  
For example, LRUD reads from the upper left corner to the right of the page, then moves down a row and continues from the left.

## 
Uses **base**, **file**, **dimensions**, **white**, **black**, **invert**, [[transformations]], **export**, and **import** from [[tilemap|Pokemon-mini.tilemap]].