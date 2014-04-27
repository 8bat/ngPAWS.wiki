**GET objno.**

If Object objno. is worn or carried, system message 25 ("I already have the _.") is printed and actions [NEWTEXT](NEWTEXT) [DONE](DONE) are performed.

If Object objno. is not at the current location, system message 26 ("There isn't one of those here.") is printed and 
actions [NEWTEXT](NEWTEXT) [DONE](DONE) are performed.

If the total weight of the objects carried and worn by the player plus Object objno. would exceed the 
maximum conveyable weight (Flag 52) then system message 43 ("The _ weighs too much for me.") is printed and 
actions [NEWTEXT](NEWTEXT) [DONE](DONE) are performed.

If the maximum number of objects is being carried (Flag 1 is greater than, or the same as, Flag 37) ("I 
can't carry any more things.") is printed and actions [NEWTEXT](NEWTEXT) [DONE](DONE) are performed.  In addition any 
current [DOALL](DOALL) loop is cancelled.

Otherwise the position of Object objno. is changed to carried, Flag 1 is incremented and system message 36 ("I now 
have the _.") is printed.