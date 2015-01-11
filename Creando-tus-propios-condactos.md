Para crear nuevos condactos necesitarás:

1. Saber programar en javascript
2. Conocer que funciones te facilita ngPAWS (si necesitas trabajar con las localidades, objetos, etc.)

Para crear un condacto nuevo , simplemente crea un fichero en la carpeta "jsl"  (javascript libraries) de la instalación de ngPAWS, llamado igual que el condacto, y con la extensión "jsp" (javascript plugin). Desde la beta 6 de ngPAWS también puedes crear una carpeta "jsl" dentro de la carpeta del juego en cuestión, y crear el fichero en su interior. La diferencia es que si lo creamos en la carpeta de ngPAWS el plugin se añadirá a todas las aventuras, lo usemos o no lo usemos, mientras que si lo añadimos en la carpeta del juego, solo se añadirá a ese juego en cuestión.

Veamos un ejemplo del contenido de uno de esos ficheros:

```
//CND EJEMPLO A 0 0 0 0

function ACCejemplo()
{
   // Hacer algo aquí
}
```

La primera línea es la cabecera, que debe ser un comentario en javascript con doble contrabarra, seguido de los caracteres CND (condacto). Justo después, en letras mayúsuculas, el nombre del condacto, seguido de una A si se trata de una acción, o una C si es una condición. Le siguen el tipo de los parámetros de la función, siendo 0 el que indica que no hay parámetro.

Añadiremos un 0 más al final en todos nuestros condactos de usuario.

Tras la cabecera, debe haber una función cuyo nombre empiece por ACC si es una accion o CND si es una condición, seguido del nombre del condacto en minúsculas. Si el condacto es una condición, la función debe devolver true o false.

En el ejemplo anterior el condacto no hace nada y no tiene parámetros. Veamos uno un poco más complicado:


```
//CND ADDSUM A 1 2 2 0

function ACCaddsum(flagno, value1, value2)
{
 setFlag(flagno, value1+value2)
}
```

En este caso la suma del valor 1 y el valor 2 se almacena en el flag "flagno".

Estos son los diferentes tipos para los parámetros. Si tienes alguna duda, en la carpeta jsl de ngPAWS hay decenas de condactos plugins que puedes mirar. Además, en condacts.js verás los condactos base de ngPAWS.


|Tipo| Función|
|---|----|
|0 | sin parámetro|
|1 | flagno|
|2 | valor |
|3 |porcentaje|
|4 |objno|
|5 |mesno|
|6|sysno|
|7|procno|
|8|locno|
|9|locno+|
|10|adjetivo|
|11|adverbio|
|12|preposición|
|13|nombre|
|14|string|
|15|verbo|

Notas importantes:

* Todo el contenido del fichero del condacto es añadido al juego. Si necesitas variables globales para ti condacto, funciones auxiliares o lo que sea lo puedes añadir antes o después de la funcion ACCxxxxx() o CNDxxxx() * Cuando crees nuevos condactos, trata de usar las funciones estándar facilitadas por runtime.js (ver abajo)
* Trata de no hacer los condactos intensivos en uso de CPU.
* Si tus condactos contienen datos que necesitan ser grabados cuando se graba la partida, echale un ojo a la seccion [hooks] (Hooks_ES).
* En general, trata no acceder a objetos, localidades, flasg leyendo directamente los arrays que contienen sus datos. Ha varias funciones creadas para hecer eso, y aunque ahora no hacen nada en especial (la función setFlag se limita a grabar el valor en el flag) en el futuro podrían hacer algo diferente, y tu plugin puede quedar anticuado o ser incompatible.

### Useful functions

|function|used for|
|----|----|
|getFlag(flagno)| gets value of a flag|
|setFlag(flagno, value)| sets valur of a flag|
|loc_here()|gets current player location|
|setConnection(locno1, dirno, locno2)| sets connection from locno1 to locno2 via direction dirno|
|getConnection(locno, dirno)|gets connection from locno in direction dirno|
|writeText(text)|writes text|
|writelnText(text)|writes text, then carriage return|
|writeObject(objno)|writes object description as it's defined in the database|
|writeText(getObjectFixArticles(objno))| writes object description, replacing articles for more natural speech. i.e. object is named "a pencil", this function returns "the pencil"|
|writeLocation(locno)|writes location description|
|clearScreen()|clears the screen|
|getResourceById(resource_type, id)| gets the filename of a resource by number, or false if not found|
|objectIsNPC(objo)|returns true if objects is NPC|
|objectIsLight(objo)|returns true if objects has light|
|objectIsWearable(objo)|returns true if objects is wearable|
|objectIsContainer(objo)|returns true if objects is container|
|objectIsAttr(objno, attrno)| returns true if object has that attribute (see variables.js for a list of attribute contants|
|objectIsNPC(objno)| Shortcut for objectIsAttr(objno, ATTR_NPC)|
|setObjectLowAttributes(objno, attrs)|sets first 32 attributes of object objno alltogether|
|setObjectHighAttributes(objno, attrs)|sets last32 attributes of object objno alltogether|
|getObjectLowAttributes(objno)|gets first 32 attributes of object objno alltogether|
|getObjectHighAttributes(objno)|gets last 32 attributes of object objno alltogether|
|getObjectLocation(objno)|gets object location|
|setObjectLocation(objno, locno)|moves object to location|
|getObjectWeight(objno)|gets weight of an object|
|getNextFreeAttribute()|gets the number of the first free object attribute (*)|

There are many more, look at runtime.js for more info. Also, remember you can call any other condact that may be of use (CNDat, CNDcarried, ACCprint, ACCoset, etc.)


(*) This function is quite useful if you want to implement a plugin library that allows the write to handle a new attribute. If your library is being used to handle a new attribute (i.e. aBig for big objects) and you decide to implement it so the aBig attribute is internally the attribute #44, what happens if another library decides to do the same and use #44 as well?. To avoid that, you can use getNextFreeAttribute() in the initialization part of your library, to get a single free attribute number, and from that very moment use it. Another library trying to implement another attribute (i.e. aLiquid) that does the same will receive a different number every time getNexFreeAttribute is called.