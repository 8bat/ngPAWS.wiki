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

You may also notice there is text before the /CTL section, cause that section is used for definitions. Please see the [txtpaws](txtpaws) section to understand that part.

### The control section (CTL)

This section is a legacy section from other authoring systems ngPAWS come from, but is no use anymore so it will be empty.

### The vocabulary section

This section includes words to be understood by the parser. It's a list of words, each one of them with a number and a type assigned. Numbers can go from 0 to 255, types can be verb, noun, adject, adverb, preposition and conjunction. If you want two words to mean the same, let them have the same type and number, for instance if you have a vehicle in your adventure (a car) you can add the noun "car" and the noun "vehicle" both with the same type (noun) and same number (178 for instace, like this)

* CAR      178 noun
* VEHICLE  178 noun

Some notes about vocabulary:
* Words with same number but different type are not considered synomyms.
* Nouns under number 20 are considered "convertible", what means they can be converted to verbs if a verb is missing (so "north" does the same than "go north").
* Verbs undernumber 14 are considered "direction verbs", so if  you have not added a specific response for a player order like "north" then ngPAWS will try to go in that direction. That doesn't happen with verbs 14 and above.
* You can leave gaps when adding vocabulary, that is, is not required that vocabulary numbers are consecutive.

### The system messages section

