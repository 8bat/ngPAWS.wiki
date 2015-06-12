**AUTOG**

A search for the object number represented by Noun (Adjective)1 is made in object word order of 
location priority; here, carried, worn.  i.e. The player is more likely to be trying to GET an object that is 
at the current location than one that is carried or worn.  If an object is found its number is passed to 
GET action. 

Otherwise if there is an object in existence anywhere in the game if Noun1 was not in the 
vocabulary then system message 26 ("There isn't one of those here.") is printed.  Else system message 8 ("I can't do that.") is printed (i.e. It is not a valid object but does exist in the game).  Either way actions [NEWTEXT](NEWTEXT) [DONE](DONE) are performed.