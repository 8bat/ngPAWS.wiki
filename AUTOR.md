**AUTOR**

A search for the object number represented by Noun (Adjective)1 is made in object word in order of 
location priority; worn, carried, here.  i.e. The Player is more likely to be trying to [REMOVE](REMOVE) a worn 
object than one that is carried or here.  If an object is found its number is passed to the [REMOVE](REMOVE) 
action.  


Otherwise if there is an object in existence anywhere in the game or if Noun1 was not in the 
vocabulary then system message 23 ("I can't do that.") is printed (i.e. It is not a valid object but does exist in the game).  Either way actions [NEWTEXT](NEWTEXT) [DONE](DONE) are performed.