**MOVE flagno**

This is a very powerful action designed to manipulate NPC's.  It allows the current LS Verb to be used to 
scan connections table for the location given in Flag flagno.  If the Verb is found then Flag flagno. is 
changed  to be the location number associated with it, and the next condact is considered.  If the verb is 
not found, or the original location number was invalid, then ngPAWS considers the next entry in the table - 
if present.  

This feature could be used to provide characters with Random movement in valid directions; by setting 
the LS Verb to a random movement word and allowing MOVE to decide if the character can go that 
way.  Note that any special movements which are dealt with in the Response for the player, must be 
dealt with separately for a NPC as well.
