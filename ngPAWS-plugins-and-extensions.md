There are several extensions for ngPAWS that can be added to your game and provide new condacts or options. To understand how to use each one read their respective instructions, but to install them you can do any of this options:

1) Copy the .jsp files found in the extension/plugin in the "jsl" folder you can find in the folder where you installed ngPAWS. Doing that will make the extension avaliable for all your games, but take in mind that it will be linked in your game even if it is not used, so think twice before puting it there.

2) Go to your game folder, and create a "jsl" folder inside, then put the .jsp files there. That will make the extension avaliable only for that game.

### Current extensions

* [Objects long descriptions by Uto](https://github.com/Utodev/ngPAWS/tree/master/plugins/longdescription_lib): allows author to define the long descriptions for objects in the objects tab, so the actions to examine those objects don't need to be programmed but are automatic.
* [Stacks/Queues by Uto](https://github.com/Utodev/ngPAWS/tree/master/plugins/stack_queue_lib): Defines structures like stacks and queues where you can add values and get them. They tend to be useful for PSI movements and to save data.
* [Sets by Uto](https://github.com/Utodev/ngPAWS/tree/master/plugins/sets_lib): Defines the set structure, that allows you add numbers to a set, remove them and check wether they are in or not. Useful to keep track of several different events.
* [Location attributes by Uto](https://github.com/Utodev/ngPAWS/tree/master/plugins/loc_attributes): Provides attributes for locations just like the attributes for objects, together with several condacts to handle them (LZERO, LNOTZERO, LSET, LCLEAR, LNEG and LINIT). It requires ngPAWS beta 9 or later.
* [Condacts sequence tags by Uto](https://github.com/Utodev/ngPAWS/tree/master/plugins/condact_sequence_lib): provides a way to include action [[condacts]] as [[sequence tags]] so some actions can be executed automatically when a given message or system message is shown.
