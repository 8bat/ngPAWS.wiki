**MODE option**

Flag 40 has been changed to "option", if value is 0, everytime a localition is described the text window will be cleared. Text window content will remain unaltered in any other case.

This is a legacy condact, to check the original logic in PAW please see below:

***
> MODE mode option
> There are five screen modes each controlled by Flag 40 and set using the MODE action thus:-

> Mode 0
> If a picture (other than 'subroutine') is present in the database, the screen is cleared to the default 
> colours and the picture drawn.  Once a key is pressed the original colours are restored, and the location 
> is described.

> Mode 1
> Text Only.  Full screen scroll.  Text is output to the screen continuously.  CLS is not active on describe.

> Mode 2.
> If a picture (other than 'subroutine') is present in the database, the screen is cleared to the default 
> colours and the picture drawn.  The original colours are restored, the area below the line given in Flag 
> 41 is cleared and text printed from the same line.

> Mode 3
> As Mode 2 above but the picture does not scroll away.

> Mode 4
> A text only mode which protects the location description as if it were a picture, all other text scrols 
> under.  You will probably need a PROTECT action at a suitable point in Process 1 (e.g. after 
> LISTOBJ?) as otherwise only as far as the last but one line of text will be protected.

> In all graphic modes above; option 2 forces the border NOT to be set to the Paper colour - it's best to 
> select this in modes 2 & 3 as the border is reset as soon as the picture is fully drawn causing an 
> annoying flicker.  Option 1 makes SM32 ("More.") appear when the screen area fils (unlike "Scroll?" 
> you cannot breakout - will, in the editor you can!).  Option 3 of course provides both options and option 
> 0 neither!  e.g. MODE 4 1 will select a fixed text window with a "More." prompt.