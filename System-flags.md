
|Flag #| Function|
|--------|-------|
| 0 | When non zero indicates game is dark (see also object 0)|
| 1 | Holds quantity of objects player is carrying (but not wearing)|
| 2 | Autodecremented when a location is described|
| 3 | Autodecremented when a location is described and it's dark (Flag 0 not 0)|
| 4 | Autodecremented when a location is described, it's dark and no object with light attribute is present.|
| 5 to 8 | Every time frame (i.e. every phrase / timeout)|
| 9 | Every time frame that it's dark|
| 10 | Every time frame that it's dark and no object with light attribute is present|
| 11 | Used by [OBJFOUND ](OBJFOUND )and [OBJNOTFOUND ](OBJNOTFOUND )to return the object that makes de condact suceed of fail.
| 12 |
|13 to 28 are free for use in your own games|

| 29 holds Picture Control flags
	Bit 7 | Set this to force picture to be drawn (LOOK)
	Bit 6 | Set this to always draw picture (PICS ON)
	Bit 5 | Set this to never draw picture (PICS OFF)
	this is set by using the GRAPHIC action|

| 30 | Score flag|
| 31 / 32 (LSB/MSB) holds number of turns player has taken (actually this is the number of phrases extracted from the player's input).|

| 33 | holds the Verb for the current logical sentence|
| 34 | holds the first Noun in the current logical sentence|
| 35 | holds the Adjective for the first Noun|
| 36 | holds the Adverb for the current logical sentence|
| 37 | holds maximum number of objects conveyable (initially 4).  Set using ABILITY action.|
| 38 | holds current location of player.|
| 39 | holds current top line of screen|
| 40 | holds screen mode (range 0 to 4..) set with MODE action.  Also bit 7 | Forces no change of Border, Bit 6 Produces "More.." when screen fills.|
| 41 | holds line number for split (if not in range 4|24 then 12 used) this is set by the PROTECT action to be the current screen line.|
| 42 | holds prompt to use (a system message number | 0 selects one of four randomly.  Set by the PROMPT action).|
| 43 | holds the Preposition in the current logical sentence.|
| 44 | holds the second Noun in the current logical sentence.|
| 45 | holds the Adjective for the second Noun|
| 46 | holds the current pronoun ("IT" usually) Noun|
| 47 | holds the current pronoun ("IT" usually) Adjective|

| 48 holds Timeout duration required
| 49 holds Timeout Control flags
	Bit 7 | Set if timeout occurred last frame
	Bit 6 | Set if data available for recall (not of use to writer)
	Bit 5 | Set this to cause auto recall of input buffer on timeout
	Bit 4 | Set this to print buffer on exit, (for use with Bit 3)
	Bit 3 | Set this to take input from lower screen
	Bit 2 | Set this so timeout can occur on ANYKEY
	Bit 1 | Set this so timeout can occur on "More..."
	Bit 0 | Set this so timeout can occur at start of input only|

Set using INPUT and TIME (as is flag 48), TIMEOUT tests bit 7 of this flag.

| 50 | holds locno. for DOALL loop. i.e. value following DOALL|
| 51 | holds last object referenced by GET / DROP / WEAR / WHATO etc.  This is the number of the currently referenced object as printed in place of any underlines in text.|
| 52 | holds player's strengths (maximum weight of objects carried and worn | initially 10)|
| 53 | holds object print flags|
	Bit 7 | Set if any object printed as part of LISTOBJ or LISTAT
	Bit 6 | Set this to cause continuous object listing i.e. LET 53 64 will make PAW list objects on the same line forming a valid sentence.

| 54 | holds the present location of the currently referenced object|
| 55 | holds the weight of the currently referenced object|
| 56 is 128 if the currently referenced object is a container|
| 57 is 128 if the currently referenced object is wearable|
| 58 & 59 should be avoided as they will be used for expansion.|
| 60 to 255 are available for your own use.|
