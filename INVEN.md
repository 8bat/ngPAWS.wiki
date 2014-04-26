**INVEN**

List the items in the player's inventory.

* INVEN is **not** affected by bit 6 of Flag 12, regarding wether the list is made with one item per line, or as a continuous listing (comma sepparated) for compatibility with older writing systems (probably referred to Quill authoring system).
* INVEN is affected by bit 3 of Flag 12, regarding wether to consider object marked with the NPC attribute as objects to list or not.
* INVEN does **not **set or clear  bit 7 of flag 12.

See also:

* [LISTAT](LISTAT)
* [LISTOBJ](LISTOBJ)