**OBJNOTFOUND attrno locno+**

This condition succeeds if there is not any object at the Location locno. with the attribute attrno. set to one. If that happens to be true, flag 11 will contain the value 255, otherwise the flag 11 value be changed and the number of the object found will be stored in it. 

_Important notes:_

* If we want to use OBJNOTFOUND with the current location we should set @38 as locno.
* OBJNOTFOUND ignores bit 3 of flag 12, that is, it will also check any object that has the NPC attribute on.

See also:

[OBJFOUND](OBJFOUND)