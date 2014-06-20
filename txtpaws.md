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

### Multimedia Resources

txtpaws can also be used to define multimedia resources in order to be used later. These are the resource types that can be created:

* Location graphic: `##define pic loc1.jpg 1` where "1" is the location number
* Standalone graphic: `##define grf escena.gif 1` where "1" is any number, but different for every standalone graphic
* Location music: `##define msc loc1.ogg 1` where "1"  is the location number
* Standalone music/sfx: `##define sfx roar.mp3 1` where "1" is any number, but different for every standalone music/sfx.

In order for this identifiers to work fine you have to put the multimedia files in the "dat" folder at the location of the txp file. 

Please notice that due to browser differences with music/sfx playing, not all browsers will accept mp3 or ogg files. ngPAWS takes this in consideration and if the browser is not supporting mp3 will try ogg file with same name, so if you want your game to play same music in different browsers, just add file in both formats in the _dat_ folder, and ngPAWS will do the hard work (you just need to define one of them). Have a look at the table [here](http://buzz.jaysalvat.com/documentation/sound/) for details about which modern browser suport which format.

### Where can I define identifiers?

Anywhere in your code, whereas it's defined before it's used. So it's not limited to the section before /CTL in your code (but is recommended to group them)

### When identifiers are not replaced?

Identifiers are not replaced when they are:

* Withing strings like in WRITE condact or messages (if the identifier is between quotes it will not be replaced)
* As side effect of the previous restriction, you cannot use identifiers within [Sequence tags](Sequence tags).

### Why those strange identifiers in the examples? (oKeyRing, lBridge)

It's just a convention, objects start with an 'o', locations start with an 'l', flags with an 'f' and constants are allways uppercase. Why? It's a convention, if you don't want to use it, don't do it, but it will make your code easier to understand.
