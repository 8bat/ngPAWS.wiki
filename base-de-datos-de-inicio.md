Para que cada autor no tenga que crear cada nueva aventura desde cero, hemos incluido lo que llamamos la base de datos de inicio, que es una aventura básica sobre la que crear la vuestra. Esta aventura ya contiene un objeto de ejemplo, una localidad de ejemplo, bastante vocabulario, y respuestas predeterminadas para las acciones del jugador más comunes (tomar, dejar, poner, atacar, hablar, saltar, etc.)

Usaréis esta base de datos cada vez que creéis una aventura nueva con el editor para Windows, o que copieis la carpeta "new_game_pack" en linux.

Si se abre el fichero con extensión txp desde el editor de Windows se creará una solapa para cada sección, en el caso de usar linux y un editor de texto cualquiera, veremos las secciones precedidas del símbolo "/". Para que esta explicación sirva para todos vosotros, pondremos el nombre de cada sección para Windows y entre paréntesis lo que veríais en el fichero los usuarios de linux.

### La sección de definiciones (en linux es lo que hay antes de la primera sección /CTL)

Es la zona que usamos para las definiciones de [txtpaws](txtpaws_es). Quizá es un poco prematuro explicar esto aquí así que os recomiendo que leais el apartado de txtpaws cuando hayáis avanzado más en la lectura.

### Las sección de control (/CTL)

Esta sección se mantiene por compatibilidad con otros sistemas como PAW PC o Superglús, pero no tiene uso alguno en ngPAWS por lo que en Windows ni se ve, y en linux ha de estar vacía.

### La sección de vocabulario (/VOC)

Esta sección incluye las palabras que entiende el parser. Se trata de una lista de palabras, cada una con un número y un tipo. Los números pueden ir de 0 a 254, y los tipos pueden ser verb, noun, adject, adverb, preposition y conjunction. Si quieres que dos palabras sean sinónimas y por tanto se puedan usar indistintamente, haz que tengan ambas el mismo tipo y número (por ejemplo "puñal" y "navaja").

```
PUÑAL   178 noun
NAVAJA  178 noun
```

Algunas notas sobre el vocabulario:

* Las palabras con el mismo número pero distinto tipo no son consideradas sinónimos.
* Los nombres con número por debajo del 20 son considerados "convertibles", lo cual quiere decir que si no hay verbo en la frase se convertirán en el verbo. De esa manera "norte" e "ir norte" se comportarán igual.
* Los verbos cuyo número sea inferior a 14 son considerados verbos de dirección, de modo que si el autor no da una respuesta específica a los mismos (ej: "Ir al norte sería precipitado.") el sistema tratará de mirar las conexiones entre localidades, y mover al personaje si la localidad actual tiene una salida en esa dirección.

* Puedes dejar huecos en el vocabulario, es decir, no es necesario que los números del mismo sean consecutivos.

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

Check here the [list of object attributes](object attributes)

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