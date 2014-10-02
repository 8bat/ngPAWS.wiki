**PUTIN objno. locno.**

If Object locno. does not exist or is not flagged as a container then a run time error is generated of "Illegal Argument".

If Object objno. is worn then system message 24 ("I can't.  I'm wearing the _.") is printed and actions [NEWTEXT](NEWTEXT) [DONE](DONE) are performed.

If Object objno. is at the current location (but neither worn nor carried), system message 49 ("I don't have the _.") is 
printed and actions [NEWTEXT](NEWTEXT) [DONE](DONE) are performed.

If Object objno. is not at the current location, but not carried, then system message 28 ("I don't have one of those.") 
is printed and actions [NEWTEXT](NEWTEXT) [DONE](DONE) are performed.

Otherwise the position of Object objno. is changed to Location locno. Flag 1 is decremented and system message 44 or 68 ("You put the _ in the " or "You put the _ on the ") is printed, then description of Object locno. and system message 51 (".") are printed.

Note that system message 44 or 68 will be chosen depending on the type of object (68 for supporter objects, 44 for others).

Note that PUTIN doesn't check if the object is present.