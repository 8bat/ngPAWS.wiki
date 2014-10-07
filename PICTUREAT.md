**PICTUREAT x y resno**

Draws the graphic resource resno. at the relative position x,y over the current location graphic.

As ngPAWS will scale the location picture depending on screen and browser resolution, the pictures drawn by PICTUREAT will be scaled too.

For instance, if our location picture has 1024x384 pixels and its displayed at its original size, we call PICTUREAT with coordinates (100,100) and the image to be painted has 50x50 pixels, then the image will be painted at position 100 100 from upper left corner of location graphic and won't be scaled. 

But if the original picture is scaled at a 50% (512x192) the graphic will appear at position 50,50 from upper left corner, and will be shown as a 25x25 image (scaled 50% too)

So to print an image over another image you don't need to calculate the current resolution, you just need to know the main location graphic size and position over that main graphics, ngPAWS will do the rest.

Nota: a picture drawn with PICTUREAT will be erased if we redescribe the location, or leave and come back, or even if we resize the browser. So usually they have to be redrawn at [the interrupt process](The interrupt process). To help with that bit 4 of flag 12 is set to one every time a resize event happens, and set to zero again when the interrupt proc finishes.

See also:

* [PICTURE](PICTURE)
* [TEXTPIC](TEXTPIC)