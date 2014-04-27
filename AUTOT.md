**AUTOT locno.**

A search for the object number represented by Noun (Adjective)1 is made in object word in order of 
location priority; in container, carried, worn, here.  i.e. The player is more likely to be trying to get an 
object out of a container which is actually in there than one that is carried, worn or here.  If an object is 
found its number is passed to the [TAKEOUT](TAKEOUT) action.  Otherwise if there is an object in existence 
anywhere in the game or if Noun1 was not in the vocabulary then system message 52 ("There isn't one of those in 
the "), a description of Object locno. and system message 51 (".") is printed.  Else system message 8 ("I can't do that.") is printed (i.e. It is not a valid object but does exist in the game).  Either way actions [NEWTEXT](NEWTEXT) [DONE](DONE) are 
performed.