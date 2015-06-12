AUTOP locno.

A search for the object number represented by Noun (Adjective)1 is made in object word in order of 
location priority; carried, worn, here.  i.e. The plyaer is more likely to be trying to PUT a carried object 
inside another than one that is worn or here.  If an object is found its number is passed to the PUTIN 
action.  

Otherwise if there is an object in existence anywhere in the game or if Noun1 was not in the 
vocabulary then system message 28 ("I don't have one of those.") is printed.  Else system message 8 ("I can't do that.") is printed (i.e. It is not a valid object but does exist in the game).  Either way actions [NEWTEXT](NEWTEXT) [DONE](DONE)  are 
performed.