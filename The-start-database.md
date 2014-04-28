So you don't have to create every new adventure from scratch, including default responses to common actions, common vocabulary, etc. we have created the start database.

The start database contains all those default response, tons of vocabulary words, and some sample locations and objects. When you create a new game by copying the folder _new_game_pack_ somewhere else, you copy a file named code.txp. That file contains the start database and it's the file you will have to edit to star entering your own game details.

We will use that start database to show how you should enter every detail needed for your game. First of all, if you open code.txp file with any text editor (we recommend using notepad++ in Windows as a free high quality editor, and not using Windows notepad) you will see it is separated in some sections, all of them formed by a slash character followed by three letters.

* /CTL      (this section is deprecated, is no use)
* /VOC      (this section includes the vocabulary)
* /STX      (this section includes system messages, default texts used by most common actions)
* /MTX      (this section includes user messages, a legacy feature that will not be used often)
* /OTX      (this section includes the text that describes an object as for "a lantern")
* /LTX      (this section includes the location descriptions)
* /CON      (this section defines the connections for locations)
* /PRO x    (this sections, where x is a number between 0 and 255, are used to define the responses to player orders)

