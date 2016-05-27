System flags control the internals of the ngPAWS engine, have a look at them cause many may be useful in your games, but be careful when modifying some fo them.

|Flag #| Function|
|--------|-------|
| 0 | When non zero indicates game is dark|
| 1 | Holds quantity of objects player is carrying (but not wearing)|
| 2 | Autodecremented when a location is described|
| 3 | Autodecremented when a location is described and it's dark (Flag 0 not 0)|
| 4 | Autodecremented when a location is described, it's dark and no object with light attribute is present.|
| 5 to 8 | Every time frame (i.e. every phrase / timeout)|
| 9 | Every time frame that it's dark|
| 10 | Every time frame that it's dark and no object with light attribute is present|
| 11 | Used by [OBJFOUND ](OBJFOUND )and [OBJNOTFOUND ](OBJNOTFOUND )to return the object that makes de condact suceed of fail.
| 12 | Several settings or options: Bit 0: if set to one, parser understands [pronominal sufixes].  Bit 1: if set to 1 it means that after founding a verb in the sentence, the parser found an unknown word, meaning that the player may have wanted to perform that action over some object but it was not recognized. Is used by ngPAWS to determine the default responses to many actions depending on its value. Bit 2: if active it means the first preposition in the SL was found after finding the first noun. Used by languages like spanish to make "DAR LA LLAVE A JOSE" and "DAR A JOSE LA LLAVE" be the same. Bit 3: if set to 1, objects with NPC attribute set are not considered for [OBJAT](OBJAT),  [LISTAT](LISTAT), [LISTOBJ](LISTOBJ), etc. Bit 4: is set to 1 if a browser resize has happened and set back to zero after every [interrupt process] (The interrupt process) execution. Bit 5: set to 1 to define spanish language, 0 (default) for english. Bit 6: reserved. Bit 7: if zero (default) objects at a container or supporter object at the current locations will be considered present, and condacts like AUTOG, GET, PRESENT, ABSENT, etc. will react accordingly. Bit 8: if set to 1, the parser will not try to guess words when player enters a typo.
|13-16| are used by the start library as temporary values |
|17 to 28| are free for use in your own games|
| 29 | (deprecated)|
| 30 | Score flag|
| 31 / 32 | Holds number of turns player has taken (actually this is the number of phrases extracted from the player's input). It's using two flags for backwards compatibility.|
| 33 | holds the Verb for the current logical sentence|
| 34 | holds the first Noun in the current logical sentence|
| 35 | holds the Adjective for the first Noun|
| 36 | holds the Adverb for the current logical sentence|
| 37 | holds maximum number of objects conveyable (initially 4).  Set using ABILITY action.|
| 38 | holds current location of player.|
| 39 | (deprecated)|
| 40 | holds mode. If mode equals zero, text window is cleared when a new location is described, otherwise is not cleared|
| 41 | (deprecated)|
| 42 | Holds the system message used for the [[PROMPT]] condact|
| 43 | holds the Preposition in the current logical sentence.|
| 44 | holds the second Noun in the current logical sentence.|
| 45 | holds the Adjective for the second Noun|
| 46 | holds the current pronoun ("IT" usually) Noun|
| 47 | holds the current pronoun ("IT" usually) Adjective|
| 48 | holds Timeout duration required|
| 49 | holds Timeout Control flags. Bits 1-6 are deprecated. Bit 7 is set if timeout occurred last frame, and if bit 0 is set then timeout can occur at start of input only. Set using [INPUT](INPUT) and [TIME](TIME) (as is flag 48), [TIMEOUT](TIMEOUT) tests bit 7 of this flag.|
| 50 | holds locno. for DOALL loop. i.e. value following DOALL|
| 51 | holds last object referenced by GET / DROP / WEAR / WHATO etc.  This is the number of the currently referenced object as printed in place of any underlines in text.|
| 52 | holds player's strengths (maximum weight of objects carried and worn | initially 10)|
| 53 | holds object print flags. Bit 7: Set if any object printed as part of [LISTOBJ](LISTOBJ) or [LISTAT](LISTAT). Bit 6: Set this to cause continuous object listing i.e. LET 53 64 will make ngPAWS list objects on the same line forming a valid sentence. Bit 5 : Set if any NPC printed as part of [LISTNPC](LISTNPC).
| 54 | holds the present location of the currently referenced object|
| 55 | holds the weight of the currently referenced object|
| 56 | Contains 32 lower object attributes |
| 57 | Contains 32 higher object attributes|
| 58 & 59| should be avoided as they will be used for expansion.|
| 60 to 255| are available for your own use.|