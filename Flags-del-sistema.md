Los flags del sistema controlan las interioridades del sistema ngPAWS. Muchos de ellos serán muy útiles en tus juegos, pero ten cuidado al modificarlos, asegurate de que sabes lo que haces.

|Flag #| Función|
|--------|-------|
| 0 | Cuando no vale cero, indica que el juego está a oscuras|
| 1 | Guarda la cantidad que el jugador lleva (pero no cuenta los que lleva puestos)|
| 2 | Su valor se autodecrementa cada vez que una localidad es descrita|
| 3 | Su valor se autodecrementa cada vez que una localidad es descrita y  está oscuro (El flag 0 no vale 0)|
| 4 | Su valor se autodecrementa cada vez que una localidad es descrita, está oscuro, y no hay objetos con el atributo de luz presentes.|
| 5 to 8 | Autodecrementados cada turno (cada orden del jugador o timeout)|
| 9 | Cada turno que esta oscuro|
| 10 | Cada turno que está oscuro y no hay objeto con el atributo de luz presente|
| 11 | Usado por  [OBJFOUND](OBJFOUND_ES) y [OBJNOTFOUND ](OBJNOTFOUND_ES) para devolver el número del objeto que hace el condacto tener éxito o fallar.
| 12 | Varias opciones de configuración: Bit 0: si vale 1, el parser entiende las [terminaciones pronominales].  Bit 1: Si vale 1 significa que tras encontrar un verbo al parsear, el parser encontró una palabra desconocica, lo cual implica que el jugador probalemente quería hacer alguna acción sobre algo que el programador no pensó. Se usa para que ngPAWS determine las respuestas por defecto a dar en muchas acciones, dependiendo de su valor puede dar una u otra respuesta. Bit 2: Si vale 1 significa que la primera preposición en la SL se encontró tras el primer nombre. Se usa en lenguajes como el español para poder hacer que  "DAR LA LLAVE A JOSE" y  "DAR A JOSE LA LLAVE" sean lo mismo. Bit 3: si vale , los objetos con el attributo aNPC no son tenidos en cuenta para [OBJAT](OBJAT_ES),  [LISTAT](LISTAT_ES), [LISTOBJ](LISTOBJ_ES), etc. Bit 4: si el valor es 1 significa que la ventana del navegador ha sido redimensionada. Se pone a cero de nuevo al finald e cada ejecución del [proceso interrupción]. Bit 5: set to 1 to define spanish language, 0 (default) for english. Bit 6: reserved. Bit 7: if zero (default) objects at a container or supporter object at the current locations will be considered present, and condacts like AUTOG, GET, PRESENT, ABSENT, etc. will react accordingly.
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
| 40 | (deprecated)|
| 41 | (deprecated)|
| 42 | (deprecated)|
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