**LISTNPC locno+**

If any objects with the NPC attribute are present then system messages 63, 64 & 65 are used to prente "You can see: ". is printed, followed by a list of all NPC objects present at the location. If there are no objects then nothing (as in null, not the word!) is printed.

Important notes:

- LISTNPC is affected by bit 6 of [[Flag 12|system flags]], regarding wether the list is made with one item per line, or as a continuous listing (comma sepparated).
- LISTNPC is **not** affected by bit 3 of Flag 12, regarding wether to consider object marked with the NPC attribute as objects to list or not, obviously it always lists NPC objects.
- If any object is found during LISTNPC action, bit 5 of flag 12 is set to 1. Otherwise is set to zero.
- LISTNPC does not list NPC objects with the aConcealed attribute.

See also:

* [LISTAT] (LISTAT)
* [LISTOBJ] (LISTOBJ)
* [INVEN] (INVEN)
* [LISTCONTENTS](LISTCONTENTS)