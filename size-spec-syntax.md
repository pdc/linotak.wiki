A size spec describes an area we want to make an image fit. 



## Syntax

*spec* ::= *length* `x` *length* *constraint*\*

*constraint* ::= `min` *ratio* | `max` *ratio*

*ratio* ::= *float* `:` *float*

*float* ::= [`0-9`]+ ( `.` [`0-9`]+ )


## Example

Scale the image down to fit inside this rectangle:

    800x600

Crop the image before scaling to ensure its width is at least half its height (so the narrowest it will be is 1:2):

    480x480 min 1:2

Crop to ensure the image is no wider than 2:1

    800x600 max 2:1

Crop the image to a square no matter what

    500x500 min 1:1 max 1:1

