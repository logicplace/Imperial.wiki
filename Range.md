Ranges represent ranges of numbers (mostly).

Basically, there are four parts to ranges: a **sequence**, a **separation**, a **repetition**, or a **special char**.

# Sequence
Has the syntax of `X-Y` where X is the starting number and Y is the ending number. Note that this is _inclusive_! For example `1-4` represents `[1,2,3,4]`  
You may also do a range in reverse, eg. `4-1` being `[4,3,2,1]`

# Separation
A separation is a break in a sequence, this is denoted by a colon. For example `1:4` is `[1,4]`

# Repetition
A repetition is multiple of a number in a row, this is denoted by an asterisk. For example `1*4` is `[1,1,1,1]`

# Special char
There are two special chars, `i` and `x`. These may only be used alone within a separation, eg. `1:x:3` is `[1,x,3]`. Though they can of course be used at the beginning or end of a range, as well.

# 
Note that you cannot chain sequences or repetition, or use repetition in a sequence or vise-versa. It is essentially that you may use either a number, sequence, repetition, or special char for each segment of a range, between separations.