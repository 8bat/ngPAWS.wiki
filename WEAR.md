**WEAR objno.**

If Object objno. is at the current location (but not carried or worn) system message 49 ("I don't have the _.") is 
printed and actions [NEWTEXT](NEWTEXT) [DONE](DONE) are performed.

If Object objno. is worn,system message 29 ("I'm already wearing the _.") is printed and action [NEWTEXT](NEWTEXT) [DONE](DONE) are performed.

If Object objno. is worn, system message  29 ("I'm already wearing the _.") is printed and actions [NEWTEXT](NEWTEXT) [DONE](DONE) are performed.

If Object objno. is not carried, SM28 ("I don't have one of those.") is printed and actions [NEWTEXT](NEWTEXT) 
[DONE](DONE) are performed.

If Object objno. is not flagged as Wearable (WR option in the object weight menu) then system message 40 ("I can't 
wear the _.") is printed.

Otherwise the position of Object objno. is changed to worn, Flag 1 is decremented and system message 37 ("I'm 
now wearing the _.") is printed.