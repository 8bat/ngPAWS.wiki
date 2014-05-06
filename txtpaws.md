txtpaws is a tool that will allow you to define identifiers in order to be used in your game instead of numbers.

In classic PAWS, you had to reference everything by number (location 8, object 4, flag 102), but using txtpaws you can define first an identifier, and then use it where you would use a number.

For instance, if you write this at the beggining of your code.txp file (before the /CTL section):

`##define loc lBridge 12`

later you can do:

`AT lBridge` instead of `AT 12`

or you can add
`N lBridge` instead of `N 12` in the connections section.

That will make your code:

* easier to write
* easier to understand if you ever have to change anything

### What can I define with txtpaw identifiers

* Locations: `##define loc lBridge 12`
* Flags: `##define flg fDragonIsFree 129`  and later do `NOTZERO fDragonIsFree` to check if the dragon is free.
* Objects: `##define obj oKeyring 7` and later do `CARRIED oKeyRing` to check if the player is carrying the keyring.
* Constants: sometimes you are using a value in many places, for instance the maximum gold the player can carry. If you later want to change the maximum gold, then you have to look for it everywhere in the code (where the player earns gold, steals it, finds it in treasures, or when the players sells something). To avoid that you can `##define const MAXIMUM_GOLD 100`, and later use MAXIMUM_GOLD.


### Where can I define identifiers?

### Where identifiers are not replaced?

* Strings (if the identifier is between quotes it will not be replaced)
* As side effect of the previous restriction, you cannot use identifiers within [Sequence tags](Sequence tags).


