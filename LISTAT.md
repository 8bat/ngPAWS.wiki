**LISTAT locno+**

If any objects are present at locno then they are listed.  Otherwise system message 53 ("Nothing at all.") is shown - you will usually have to precede this action with a message along the lines of "In the box is;" etc.  


It is possible to create an alternative to the [INVEN](INVEN) action by using 254 & 253 as parameters for LISTAT.

Important notes:

- LISTAT is affected by bit 6 of [[Flag 12|system flags]], regarding whether the list is made with one item per line, or as a continuous listing (comma sepparated).
- LISTAT is affected by bit 3 of Flag 12, regarding whether to consider object marked with the NPC attribute as objects to list or not.
- If any object is found during LISTAT action, bit 7 of flag 12 is set to 1. Otherwise is set to zero.
- LISTAT does not list objects with the aScenery or aConcealed attributes.

See also:


* [INVEN](INVEN)
* [LISTOBJ](LISTOBJ)
* [LISTNPC](LISTNPC)
* [LISTCONTENTS](LISTCONTENTS)