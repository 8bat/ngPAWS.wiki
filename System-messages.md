System messages are predefined messages used by several of the internal ngPAWS routines (like the one for taking or droping objects, moving in different directions, etc.) You can change them so your adventure provides response more close to the context of your game.

For notes about backwards compatibility with PAW and Superglus please see [backwards compatibility](Backwards compatibility) section.



|Systme message #| Function|
|----------|------------|
|0 | is used instead of the location description when it is dark.|
|1 | is printed by LISTOBJ if at least one object is present.|
|2 to 5 | (deprecated) |
|6 | is produced by the parser when no further phrase can be understood.|
|7 | is produced if no action was carried out (or [NOTDONE](NOTDONE) was) in Response when the Verb is < 14|
|8 | is produced if no action was carried out (or [NOTDONE](NOTDONE) was) in Response when the Verb is > 13|
|9 to 11 | are printed by the [END](END) action.|
|12 | printed by [QUIT](QUIT)|
|13 and 14 | are printed by the [END](END)action|
|15 | the [OK](OK) action message.|
|16 | (deprecated)|
|17 to 20 | are the [TURNS](TURNS) action messages.|
|21 and 22 | are the [SCORE](SCORE) action messages.|
|23 and 29 | are the first of many messages produced by the object manipulating actions.|
|30 | the positive response expected by [END](END)and [QUIT](QUIT).|
|31 | the negative response expected by [END](END)and [QUIT](QUIT).|
|32 | produced when a screen full of text has appeared.|
|33 | (deprecated)|
|34 | (deprecated)|
|35 | displayed when a timeout occurs|
|36 to 45 | are more messages produced by the object manipulating actions.|
|46 | the link between objects when listing continuously|
|47 | the final link between the last two objects when listing|
|48 | the termination of a list of objects (printed by both [LISTOBJ](LISTOBJ) and [LISTAT](LISTAT), so take care.)|
|49 and 50 | yet more object messages|
|51 | the termination for a compound sentence on [PUTIN](PUTIN) / [TAKEOUT](TAKEOUT) (and [AUTOP](AUTOP) / [AUTOT](AUTOT))|
|52 | a final object message|
|53 | message for [LISTAT](LISTAT) action if no objects found.|
|54-60 | used for several save/restore game actions|
|61| (deprecated)|
|62| Like system message 6 but when the parser was unable to understand a single word.|
|63-65|	 Used by [LISTNPC](LISTNPC) condact for listing NPCs.|
|66|	 Used by [LISTAT](LISTAT) to list contents of transparent containers.|
|67|	 Used by [LISTAT](LISTAT) to list objects over a supporter object.|
|68|	 Similar to message 44, but for supporter objects: You put _ on xxxxx.|