Hooks are the way ngPAWS allows the author of plugin libraries and condacts to intervene in some internal processes.

For instance, let's say we have a new set of plugin condacts that allow managing attributes for the locations (in the same way ngPAWS have attributes for objects). Probably the library would include some kind of locationAttributes[] array, and also a locationAttributes_start[] to store the original status of the attributes (so it can be restored if the game/story is restarted)

We have managed to have that information ready and we can play with that extension working, but now when we save the game and restore it, as the SAVE/RESTORE condacts don't know about those attributes, their value is lost.

There is a hook that happens just before saving the game, and another that happens just before restoring it, that will allow the plugin author to intervene, and do his/her stuff there.

The hooks are functions that are called at some point in the ngPAWS runtime whose implementation does nothing by default, but you as author can replace them with your own javascript code, in order to get them doing what you want.

To replace a hook, a plugin library can just replace that function, for instance:

```
\\LIB WriteHook Replacement

var old_mylibname_writeHook = h_writeText;

h_writeText = function (text)
{
   text = text.toUpperCase();
   text = old_writeHook(text);
   return text;
}
``` 

h_writeText is a hook that happens every time ngPAWS is going to print text in screen, it receives the text to be printed and (by default) returns exactly the same text. In the implementation above instead of returning the same text, it returns the text in uppercase, so without having to modify the start database, nor our game code, we can change all output text.

Replacing this text may allow you to change a word for other under some conditions (for instance replace "knife" with "bloody knife" after killing some orc) or implement a profanity filter, so even if the player types something, the ngPAWS output will be hidden.

### The hooks

**h_init = function()**

Is called first by the start() function that runs when the game starts for the first time

**h_post =  function()**

Is called last by the start() function that runs when the game starts for the first time

**h_writeText =  function (text)**

Is called when the engine tries to write any text, receives the text that is about to be printed and should return the text to write (same text of modified version).

**h_playerOrder = function(player_order)**

Is called every time the user types any order, receives the order and should return the order (you can use it to change player order in case the player is supposed to me mind controlled).

**h_description_init =  function ()**

Is called every time a location is described, just after the location text is written.

**h_description_post = function()**

Is called every time a location is described, just after the process 1 is executed.

**h_saveGame = function(savegame_object)**

Is called when the savegame object has been created, in order to be able to add more custom properties. it should return the savegame_object, but you can add new properties 

`savegame_object.locationsAttributes = locationsAttributes;`

**h_restoreGame = function(savegame_object)**

Is called after the restore game function has restored the standard information in savegame, in order to restore any additional data included in a patched (by h_saveGame) savegame.

**var h_invalidOrder = function(player_order)**

Is called before writing a message about player order beeing impossible to understand. Maybe you can add an ajax call to some server of your in order to know what the players are typing but your game does not understand at all.

**h_sequencetag = function (tagparams)**

Is called when a sequence tag is about to be resolved, as a chance for some external function to implement it. Default hook just returns empty string. If hooked library returns empty string, the standarad sequence tags will be checked. The tagparams is an array that contains an element per each part in a sequence tag. i.e {SUMFLAGS|12|23} will provide ['SUMFLAGS','12','13']. There is a sample hook library in the sample plugins folder that will clarify this much better than any documentation.

**h_keydown = function (event)**

This hook is called anytime a key is pressed ,so it is actually a very powerful hook, that may allow any plugin to expand ngpaws easily. Please notice that it is called even when the player types in the input zone. The event received is the usual "onkeydown" javascript event, so for instance event.keyCode will contain the code of key pressed.

This event default return value is true, and when it's finished the standar keydown actions will be executed (as detecting ESC if we are at the transcript screen, exiting from ANYKEY or GETKEY pauses, etc.). Returning false may be useful if you want to replace the way ngpaws react to some key pressings.

**h_code = function (str)**

This is a special hook as is the back link from reponse/processes code to javascript. It is called whenever the writer enters the [HOOK](HOOK) condact in the code, followed by the string parameter that the writer types (i.e. if writer types HOOK "HELLO" the hook will be called with parameter "HELLO"). It can be used in library plugins, in order to implemente some default responses or behaviour within the response table or process tables. For instance a library that implements a way to mix objects that are liquids, may develop their own response table entries in javascript actions via this hook. Please notice that there is already several calls to this HOOK feature in the start database:

* HOOK "RESPONSE_START" -> At the beginning of the response table
* HOOK "RESPONSE_USER" -> At the point in response table where the writer reponses are entered
* HOOK "RESPONSE_DEFAULT_START" -> At the point in the reponse table where the default reponses start
* HOOK "RESPONSE_DEFAULT_END" -> At the end of the reponse table (after the default reponses)
* HOOK "PRO1" -> At the start of process 1
* HOOK "PRO2" -> At the start of process 2

Please notice that though there are some predefined code hooks in the start database, the writer or a programmer colleague can enter their own javascript code anywhere just by calling HOOK "something" and provide an implementation in the h_code hook. Though that can be also done using the [EXTERN](EXTERN) condact, the HOOK condact is more powerful.

**h_preProcess = function (procno)**

This hook is called every time a process is executed (included response table, process 0), just before running it.

**h_postProcess = function (procno)**

This hook is called every time a process is executed (included response table, process 0), just after exiting it, and no matter if it ended by DONE, NOTDONE or whatever.

The difference with h_code hook with the RESPONSE_DEFAULT_END option, is that hook is only run if the execution of process reachs that position (what would not happen if a DONE or NOTDONE is executed before) whereas the h_postProcess hook is called in any case.

### Chaining hooks

It is possible to chain several hook calls so different libraries can, for instance, make a change to the output in h_writeText. The trick is allways calling the previous hook from the new hook, as it is done in the sample above, and use global vars to keep that information (old_writeHook  in the sample above).


