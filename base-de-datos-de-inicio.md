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

### Los mensajes del sistema (/STX)

Los mensajes del sistema son una serie de mensajes comenzando por un caracter "/" y un número, que definen el número de mensaje. Se trata de respuestas por defecto del sistema, en general heredadas de PAW y otros sistemas anteriores. Puedes modificarlos si crees que son demasiado serios o demasiado poco serios, o que simplemente no encajan con el tono de tu aventura, pero asegurate de que mantienen el sentido.

Normalmente no tiene sentido añadir más mensajes del sistema que los que hay, de hecho es poco recomendable porque podrían entrar en conflicto con futuras expansiones de ngPAWS.

### Los mensajes de usuario (/MTX)

Son mensajes como los anteriores pero que pueden ser definidos por el usuario. En realidad este legado de PAWS es muy poco usado en ngpAWS, porque puedes hacer directamente WRITE:

`WRITE "You open the door."`

Antes, definias el mensaje 50 en la tabla de mensajes, y luego ponías:

`MESSAGE 50`

En cualquier caso, hoy en día aún hay casos en los que puede ser útil un mensaje de este tipo, pero no es el momento de explicarlo, por ser bastante avanzado.

Los números de mensajes no tienen por que ser consecutivos, puede haber huecos.

### La seccion de objetos (/OTX)

Es similar a las secciones de mensajes, pero los textos se refieren a cada objeto, quedando así los objetos numerados.

```
/0
una antorcha
/1
una caja
```

En este caso NO puede haber huecos en el listado, los números deben ser consecutivos

### La sección de localidades (/LTX)

Similar a las secciones anteriores, pero para los textos de las localidades, que igualmente quedan numeradas y no puede haber huecos.

```
/0
Estás en tu casa, puedes ver una puerta al este.
/1
Estás en tu jardín, puedes ver la puerta de entrada al oeste.
```

Importante: los objetos que son contenedores (una caja) o superficies (una mesa) utilizan la localidad de igual número para depositar los objetos que tienen dentro o encima. Es por eso que no debe usarse como localidad, aquellas que compartan número con un objeto de ese tipo, o todo objeto puesto en el contenedor o superficie aparecería allí. Como "no usar un número de localidad es incompatible con que los números sean consecutivos, simplemente definiremos una localidad "en blanco". Por ejemplo en los casos anteriores el objeto "caja" es el objeto 1, y la localida 1 es el jardín. Si lo dejaramos así todo lo que metieramos en la caja aparecería en el jardín. Lo que hacemos es "saltarnos" la localida 1 así:

```
/0
Estás en tu casa, puedes ver una puerta al este.
/1
/2
Estás en tu jardín, puedes ver la puerta de entrada al oeste.
```

### La sección de conexiones (/CON)

Esta seccion detalla las conexiones existentes entre localidades al inicio del juego (luego pueden cambiarse si por ejemplo abrimos una puerta o dinamitamos una pared).

La seccion es similar a la de localidades, excepto que tras cada número de localidad, hay una serie de conexiones. Los números de localidad deben ser consecutivos, si una localidad no tiene conexiones simplemente se pone su número y se deja en blanco.

```
/0
SALIR 2
ESTE 2
/1
/2
OESTE 0
ENTRAR 0

```

Como véis, nada impide poner más de una conexión que lleve al mismo sitio (ESTE o SALIR, OESTE o ENTRAR)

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