So you don't have to create every new adventure from scratch, including default responses to common actions, common vocabulary, etc. we have created the start database.

The start database contains all those default response, tons of vocabulary words, and some sample locations and objects. When you create a new game by copying the folder _new_game_pack_ somewhere else, you copy a file named code.txp. That file contains the start database and it's the file you will have to edit to star entering your own game details.

We will use that start database to show how you should enter every detail needed for your game. First of all, if you open code.txp file with any text editor (we recommend using notepad++ in Windows as a free high quality editor, and not using Windows notepad) you will see it is separated in some sections, all of them formed by a slash character followed by three letters.

```
/CTL      (this section is deprecated, is no use)
/VOC      (this section includes the vocabulary)
/STX      (this section includes system messages, default texts used by most common actions)
/MTX      (this section includes user messages, a legacy feature that will not be used often)
/OTX      (this section includes the text that describes an object as for "a lantern")
/LTX      (this section includes the location descriptions)
/CON      (this section defines the connections for locations)
/OBJ      (this section defines the objects details: weight, initial location, attributes, words, etc.)
/PRO x    (this sections, where x is a number between 0 and 255, are used to define the responses to player orders)
```

You may also notice there is text before the /CTL section, cause that section is used for definitions. Please see the [txtpaws](txtpaws) section to understand that part.

### The control section (CTL)

This section is a legacy section from other authoring systems ngPAWS come from, but is no use anymore so it will be empty.

### The vocabulary section (VOC)

This section includes words to be understood by the parser. It's a list of words, each one of them with a number and a type assigned. Numbers can go from 0 to 255, types can be verb, noun, adject, adverb, preposition and conjunction. If you want two words to mean the same, let them have the same type and number, for instance if you have a vehicle in your adventure (a car) you can add the noun "car" and the noun "vehicle" both with the same type (noun) and same number (178 for instace, like this)

```
CAR      178 noun
VEHICLE  178 noun
```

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

### The objects texts section (OTX)

Similar to messages sections, but referred to the objects, this section contains the way the objects will be listed when appearing in a location, inventory, or as part of a system message. In this case the numbers must be consecutive (there should be no gaps among objects).

### The locations section (LTX)

Similar to messages sections, but referred to the locations, this section contains the way the locations are described when the players enter each of them. In this case the numbers must be consecutive (there should be no gaps among locations).

### The connections section (CON)

This section details the connections existing when the game starts. Basically there will be a list of locations similar to the one in the LTX section, but for every location instead of the description you will find a list of directions and destination locations:

```
/1
NORTH 7
EAST 2

/2
WEST 1

/7
S 1
```
### The objects section (OBJ)

To define an object in ngPAWS, you will need to provide the following information:

* The location where the object is at the beginning (if any).
* The weight of that object.
* The noun (and adjective if needed) to identify that object in the vocabulary.
* The object attributes

An object may located at some location (the river bank, the yellow room, the hall), may be carried, may be worn, or may just be unreachable when the game starts. ngPAWS has a three special locations that can be used to define the three last options:

| Special location | Loc # | shortcut |
|----|----|----|
| Carried |  254 | CARRIED|
| Worn    |  253 | WORN   |
| Nowhere |  252 | NON_CREATED|

When you define where an object is when game/story starts you may use its location number (or identifier, see [txtpaws](txtpaws)) or use any of those three special locations (you can use the number, or the shortcut, both are understood by ngPAWS)

An object may be light like a feather, or heavy like an iron chest, and is up to you to decide how much each object weights. ngPAWS does not define a unit to be used when defining weight, is also your decision. You may use pounds, or kilograms, or grams.. whatever you prefer, just keep the same unit for every object. You need to know though, that by default the player can carry up to 10 units of weight, so either you take that into consideration, or you change that limit (you will know how later).

An object may be referred by just a name  "LATERN" for the object "a lantern" or by name plus adjective "WHITE BOX". Usually you don't bother to use the adjective except that is needed (you have a red box and a white box).

Finally, objects may have attributes. An attribute is a feature an object may have or not, so an object is big or nor, is black or not, is flexible or not, but can't be 50% flexible or 20% big. ngPAWS includes some standard attributes to be used, meaning that those attributes are controlled by the system messages and the start database, in order to provide default responses to player's actions on these objects. 

The standard object attributes (inherited from PAWS) are:

* aLight (object produces light)
* aWear (object is wearable)
* aContainer (object can contain other objects)

Superglus introduced the aNPC attribute:

* aNPC (object is actually an NPC)

ngPAWS introduces several more attributes:

* aConcealed (object is hidden, so it won't be listed by LISTAT, LISTOBJ or LISTNPC, but all other condacts as PRESENT or ABSENT will detect it)
* aEdible (object is edible, can be eaten)
* aStatic (object is part of the room and cannot be taken or moved)
* aEnterable (player can enter the object, i.e. entering a big cauldron)
* aFemale (object is female, this will affect start database messages)
* aLockable (object is lockable, used by the english start database but not by the spanish)
* aLocked (object is locked, usually used together with aLockable)
* aMale (object male, this will affect start database messages)
* aNeuter (object is neuter, this will affect start database messages)
* aOpenable (object can be opened/closed, i.e. a box)
* aOpen (object is open, usually used together with aOpenable)
* aPluralName (object is plural, this will affect start database messages)
* aTransparent (player can see through object, if container, contents can be seen)
* aScenery (like aStatic, but the object is not even listed when listing objects in the room)
* aSupporter (object is a supporter, can have other object on top)
* aSwitchable (object is switchable)
* aOn (object is switched on, usually used together with aSwitchable)
* aDrinkable (object is drinkable)

You can set these attributes when defining the objects, and then the start database and the ngPAWS engine use them, or you can use them yourself in your responses, for example checking if an object produces light when player says "ENLIGHTEN CAVE WITH XXXXXXX".

Also, ngPAWS allow you to define your own attributes. In this case you will decide what they will be used for. For instance you may want the player to go through a small crack in a cave, but then he/she cannot carry big objects through it. If you create a new attribute "big" for the objects, you will be able to check later if the user is carrying some big object and so he/she cannot go through the crack without dropping them first.

There are 64 different attributes avaliable, though the standard ones use the first 4 attributes, so you have 60 left for your own purposes.

So, these would be an usual object definition section:

```
/0    CARRIED        1        TORCH      _           ATTR aLight
/1    WORN           1        BACKPACK   _           ATTR aWear aContainer
/2    7              1        BOX        WHITE       ATTR aContainer
/3    252            1        BOX        RED         ATTR aContainer
/4    12             3        SWORD      _           ATTR
```

What do we have here?

In first row you see definition for object 0, tha may be referred by the noun "torch" (adjetive not needed thus the underscore char), weigths 1 unit, is carried by the player when the game starts, and produces light.

Second row is for object #1, that can be referred by "BACPACK" in the vocabuary, it's worn on game start and is a container, but also wearable. It weights 1 unit too.

Then another object, can be referred by the words "WHITE BOX", weights one unit and it located at location #7- It's a container.

Object #3 is another box, this time adjective used is "RED", in general is similar to the previous box except that when game starts, it's nowhere (252, NON_CREATED).

Finally object #4 can be referred by name "SWORD", weights 3 units and it's at location 12 at start. It doesn't have any special attributes.

If we would have defined our own "big" attr, probably this section would have been like this (assuming boxes are small):

```
/0    CARRIED        1        TORCH      _           ATTR aLight
/1    WORN           1        BACKPACK   _           ATTR aWear aContainer aBig
/2    7              1        BOX        WHITE       ATTR aContainer
/3    252            1        BOX        RED         ATTR aContainer
/4    12             3        SWORD      _           ATTR aBig
```

**Important:** 

* In order for any word to be used in this section, you have to add them to the vocabulary section before.
* The space within a container object is actually a location, and it's always the location whose number is the same than the object number. So in this sample locations 1, 2 and 3 will be the locations where the items you put in backpack, white box and red box are actually placed. To avoid problems, you must always leave those locations free (don't use them). As location numbers must be consecutive, just put some text as description that reminds it to you later ("inside the backpack"), and make sure those locations are isolated (no connections lead there),except if you want the player to be able to enter the backpack for any reasons (for instance after eating a cake that says "eat me!").

### The processes (PRO)

Processes are were responses happen, if you want to add a response to some player order you have to add it there. 

There are some processes that have predefined functions:

* Process 0: the response table
* Process 1: unattended events that happen after describing a location
* Process 2: unattended events that happen after response to player

We will detail how in the next chapter. 

[Go to next chapter: The response table](The response table)