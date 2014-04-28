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
* /OBJ      (this section defines the objects details: weight, initial location, attributes, words, etc.)
* /PRO x    (this sections, where x is a number between 0 and 255, are used to define the responses to player orders)

You may also notice there is text before the /CTL section, cause that section is used for definitions. Please see the [txtpaws](txtpaws) section to understand that part.

### The control section (CTL)

This section is a legacy section from other authoring systems ngPAWS come from, but is no use anymore so it will be empty.

### The vocabulary section (VOC)

This section includes words to be understood by the parser. It's a list of words, each one of them with a number and a type assigned. Numbers can go from 0 to 255, types can be verb, noun, adject, adverb, preposition and conjunction. If you want two words to mean the same, let them have the same type and number, for instance if you have a vehicle in your adventure (a car) you can add the noun "car" and the noun "vehicle" both with the same type (noun) and same number (178 for instace, like this)

* CAR      178 noun
* VEHICLE  178 noun

Some notes about vocabulary:
* Words with same number but different type are not considered synomyms.
* Nouns under number 20 are considered "convertible", what means they can be converted to verbs if a verb is missing (so "north" does the same than "go north").
* Verbs undernumber 14 are considered "direction verbs", so if  you have not added a specific response for a player order like "north" then ngPAWS will try to go in that direction. That doesn't happen with verbs 14 and above.
* You can leave gaps when adding vocabulary, that is, is not required that vocabulary numbers are consecutive.

### The system messages section (STX)

The system messages section is a list of texts starting by a slash and a number, defining the message number. Is not usual nor recommended to add more system messages that those that already exist, but you can change them to fit your game needs (in order to make them less or more serious, more funny, etc. depending on your game style). System message numbers don't need to be consecutive.

### The user messages section (MTX)

In a similar way to system messages, they must be consecutive. User messages is a legacy feature that will not be used too much in ngPAWS, now if you want to write  a text as a response you can do it directly

`WRITE "You open the door."`

before, you had to create a user message  "message 50 = You open the door" and the print it:

`MESSAGE 50`

Message numbers don't need to be consecutive.

### The objects section (OTX)

Similar to messages sections, but referred to the objects, this section contains the way the objects will be listed when appearing in a location, inventory, or as part of a system message. In this case the numbers must be consecutive (there should be no gaps among objects).

### The locations section (LTX)

Similar to messages sections, but referred to the locations, this section contains the way the locations are described when the players enter each of them. In this case the numbers must be consecutive (there should be no gaps among locations).

### The connections section (CON)

This section details the connections existing when the game starts. Basically there will be a list of locations similar to the one in the LTX section, but for every location instead of the description you will find a list of directions and destination locations:

```ruby
/1
NORTH 7
EAST 2

/2
WEST 1

/7
S 1
```


