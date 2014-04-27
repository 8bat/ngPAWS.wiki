**TAKEOUT objno. locno.**

If Object locno. does not exist or is not flagged as a container then a run time error is generated "Illegal Argument".

If Object objno. is worn or carried, system message 25 ("I already have the _.") is printed and actions NEWTEXT 
DONE are performed.

If Object objno. is at the current location, system message 45 ("The _ isn't in the"), a description of Object locno. 
and system message 51 (".")is printed and actions [NEWTEXT](NEWTEXT) [DONE](DONE) are performed.

If Object objno. is not at the current location and not at Location locno. then system message 52 ("There isn't one of 
those in the"), a description of Object locno. and system message 51 (".")is printed and actions [NEWTEXT](NEWTEXT)  [DONE](DONE)are performed.

If Object locno. is not carried or worn, and the total weight of the objects carried and worn by the player 
plus Object objno. would exceed the maximum converyable weight (Flag 52) then system message 43 ("The _ 
weighs too much for me.") is printed and actions [NEWTEXT](NEWTEXT) [DONE](DONE) are performed.

If the maximum number of objects is being carried (Flag 1 is greater than, or the same as, Flag 37), 
system message 27 ("I can't carry any more things.") is printed and actions [NEWTEXT](NEWTEXT) [DONE](DONE) are performed.  In 
addition any current [DOALL](DOALL) loop is cancelled.

Otherwise the position of Object objno. is changed to carried, Flag 1 is incremented and system message  36 ("I now 
have the _.") is printed.

Note that TAKEOUT doesn't check if the object is present.