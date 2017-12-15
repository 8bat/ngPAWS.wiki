**INVEN**

List objects in the player's inventory.

* INVEN is **not** affected by bit 6 of [[Flag 12|system flags]], regarding whether the list is made with one item per line, or as a continuous listing (comma sepparated) for compatibility with older writing systems (probably referred to Quill authoring system).
* INVEN is affected by bit 3 of [[Flag 12|system flags]], regarding whether to consider object marked with the NPC attribute as objects to list or not.
* INVEN does **not** set or clear  bit 7 of [[Flag 12|system flags]].
* INVEN list all objects, no matter if they have the aConcealed, aNPC or aScenery attribute. If the player managed to get those item in his/her inventory, they will be listed.

See also:

* [LISTAT](LISTAT)
* [LISTOBJ](LISTOBJ)
* [LISTNPC](LISTNPC)
* [LISTCONTENTS](LISTCONTENTS)