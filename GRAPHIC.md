**GRAPHIC option**

This allows the way in which pictures are dealt with by PAW, there are two valid 
options:

0 - No pictures are ever draw.

1 - Pictures are drawn.

You may consider this as a GRAPHICS ON/OFF feature.

Note: In original PAWS it worked in a different way, please see below for original description:


***

> GRAPHIC option

> This allows the way in which pictures are dealt with by PAW to be modified, there are three valid 
> options;

> 0 - Normal, any picture present for a location is drawn when the player first visits that location, and then 
> only if pictures are turned ON or a temporary redraw is requested.

> 1 - OFF, any pictures are completely ignored by PAW, even if a temporary redraw is requested.

> 2 - ON, any picture present for a location is drawn every time the player visits that location.

> There is an option 3 (option = 2+1) but pictures OFF takes priority anyway, so it is redundant.  The 
> current picture for a location can be redrawn by adding 128 to flag 29, this is a temporary redraw, which 
> can be used for when the player requests the picture in Normal mode.  i.e. PLUS 29 128 DESC would 
> be required entry in Response.

> This allows the way in which pictures are dealt with by PAW to be modified, there are three valid 
> options;

> 0 - Normal, any picture present for a location is drawn when the player first visits that location, and then 
> only if pictures are turned ON or a temporary redraw is requested.

> 1 - OFF, any pictures are completely ignored by PAW, even if a temporary redraw is requested.

> 2 - ON, any picture present for a location is drawn every time the player visits that location.

> There is an option 3 (option = 2+1) but pictures OFF takes priority anyway, so it is redundant.  The 
> current picture for a location can be redrawn by adding 128 to flag 29, this is a temporary redraw, which 
> can be used for when the player requests the picture in Normal mode.  i.e. PLUS 29 128 DESC would 
> be required entry in Response.