**REMOVE objno**

If Object objno. is carried or at the current location (but not worn) then system message 50 ("I'm not wearing the 
_.") is printed and actions [NEWTEXT](NEWTEXT) [DONE](DONE) are performed.

If Object objno. is not worn, system message 23 ("I'm not wearing one of those.") is printed and actions [NEWTEXT](NEWTEXT) [DONE](DONE) are performed.

If Object objno. is not flagged as wearable (and thus removable) then system message 41 ("I can't remove the _.") is 
printed and actions [NEWTEXT](NEWTEXT) [DONE](DONE) are performed.

If the maximum number of objects is being carried (Flag 1 is greater than, or the same as, Flag 37), 
system message 42 ("I can't remove the _.  My hands are full.") is printed and actions [NEWTEXT](NEWTEXT) [DONE](DONE) are performed.

Otherwise the position of Object objno. is changed to carried.  Flag 1 is incremented and system message 38 ("I've 
removed the _.") printed.