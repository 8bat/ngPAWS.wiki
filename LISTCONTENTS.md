**LISTCONTENTS locno**

If any objects are present then they are listed between brackets, preceded by system message 66 if the object is a container or system message 67 if the object is a supporter.


Important notes:

- LISTCONTENTS is not affected by bit 6 of [[Flag 12|system flags]], regarding whether the list is made with one item per line, or as a continuous listing. It always does continuous listing.
- LISTCONTENTS is affected by bit 3 of Flag 12, regarding whether to consider object marked with the NPC attribute as objects to list or not.
- If any object is found during LISTCONTENTS action, bit 7 of flag 12 is set to 1. Otherwise is set to zero.
- LISTCONTENTS does not list objects with the aScenery or aConcealed attributes.
- If the location contains no objects or they are all not listable, then LISTCONTENTS prints nothing at all (not even the brackets or system messages).

See also:


* [INVEN](INVEN)
* [LISTOBJ](LISTOBJ)
* [LISTNPC](LISTNPC)
* [LISTAT](LISTAT)