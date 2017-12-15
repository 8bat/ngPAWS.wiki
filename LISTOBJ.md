**LISTOBJ**

If any objects are present in the player current location then system message 1 ("I can see:") is shown, followed by a list of all items present.  If there are no objects then nothing is printed.

Important notes:

- LISTOBJ is affected by bit 6 of [[Flag 12|system flags]], regarding whether the list is made with one item per line, or as a continuous listing (comma sepparated).
- LISTOBJ is affected by bit 3 of Flag 12, regarding whether to consider object marked with the NPC attribute as objects to list or not.
- If any object is found during LISTOBJ action, bit 7 of flag 12 is set to 1. Otherwise is set to zero.
- LISTOBJ does not list objects with the aScenery or aConcealed attributes.

See also:

* [LISTAT](LISTAT)
* [LISTNPC](LISTNPC)
* [INVEN](INVEN)
* [LISTCONTENTS](LISTCONTENTS)