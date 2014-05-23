**LISTOBJ**

If any objects are present then system message 1 ("I can also see:") is printed, followed by a list of all objects present at the current location.  If there are no objects then nothing (as in null, not the word!) is printed.

Important notes:

- LISTOBJ is affected by bit 6 of Flag 12, regarding wether the list is made with one item per line, or as a continuous listing (comma sepparated).
- LISTOBJ is affected by bit 3 of Flag 12, regarding wether to consider object marked with the NPC attribute as objects to list or not.
- If any object is found during LISTOBJ action, bit 7 of flag 12 is set to 1. Otherwise is set to zero.
- LISTOBJ does not list objects with the aScenery or aConcealed attributes.

See also:

* [LISTAT](LISTAT)
* [LISTNPC](LISTNPC)
* [INVEN](INVEN)
* [LISTCONTENTS](LISTCONTENTS)