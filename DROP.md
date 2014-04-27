**DROP objno.**

If Object objno. is worn then system message 24 ("I can't.  I'm wearing the _.") is printed and actions [NEWTEXT](NEWTEXT) [DONE](DONE) are performed.

If Object objno. is at the current location (but neither worn nor carried), system message 49 ("I don't have the _.") is 
printed and actions [NEWTEXT](NEWTEXT) [DONE](DONE) are performed.

If Object objno. is not at the current location then SM28 ("I don't have one of those.") is printed and 
actions [NEWTEXT](NEWTEXT) [DONE](DONE) are performed.

Otherwise the position of Object objno. is changed to the current location, Flag 1 is decremented and 
system message 39 ("I've dropped the _.") is printed.