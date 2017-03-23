**DOALL locno+**

Another powerful action allows the implementation of an 'ALL' type command.

1. An attempt is made to find an object at Location locno.  If this is unsuccessful the DOALL is 
cancelled and action [DONE](DONE) is performed.

2. The object number is converted into the LS Noun1 (and Adjective1 if present) by reference to the 
object word table.  If Noun (Adjective)1 matches Noun (Adjective)2 then a return is made to step 1.  
This implements the "Verb ALL EXCEPT object" facility of the parser.

3 - The next entry in the table is then considered.  This effectively converts a phrase of 
"Verb All" into "Verb object" which is then processed by the table as if the player had typed it in. Note that no condact after DOALL in same entry is ever executed.

4 - When an attempt is made to exit the current table, if the DOALL is still active (i.e. has not been 
cancelled by an action) then the attention of ngPAWS is returned to the DOALL as from step 1; with the 
object search continuing from the next highest object number to that just considered.

The main ramification of the search method through the object word table is; objects which have the 
Same Noun (Adjective) description (where the game works out which object is referred to by its 
presence) must be checked for in ascending order of object number, or one of them may be missed.

Use of DOALL to implement things like OPEN ALL must account for the fact that doors are often flags 
only and would have to be made into objects if they were to be included in a DOALL.