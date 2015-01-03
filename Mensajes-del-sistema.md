Los mensajes del sistema son mensajes predeterminados usados por ngpaws (por ejemplo los mensajes que aparecen cuando se toman o dejan objetos, los movimientos en distintas direcciones, etc.). Puedes cambiarlos en caso que quieras que dichos mensajes encajen mejor con el contexto de tu aventura.

Para notas sobre compatibilidad hacia atrás con PAW y Superglús tienes estes artículo: [compatibilidad hacia atras](compatibilidad hacia atras)



|Nº de mensaje| Función|
|----------|------------|
|0 | aparece en lugar de la descripción de localidad si la localidad está oscura.|
|1 | aparece si la lista escrita por [LISTBOBJ](LISTOBJ_ES) tiene al menos un objeto.|
|2 to 5 | (obsoletos, no se usan) |
|6 | aparece cuando el parser no puede entender nada de lo tecleado por el jugador.|
|7 | aparece cuando no se ha ejecutado ningun acción (o se ejecutó [NOTDONE](NOTDONE_ES)) en la tabla de respuesta y el verbo es inferior al verbo 14|
|8 | aparece cuando no se ha ejecutado ningun acción (o se ejecutó [NOTDONE](NOTDONE_ES)) en la tabla de respuesta y el verbo es superior o igual al verbo 14|
|9 | Llevas (acción [INVEN](INVEN_ES) )|
|10 | Mensaje mostrado al listar objetos si el objeto lo llevamos puesto "(puesto)" |
|11 | Mensaje mostrado por la acción INVEN cuando el jugador no lleva nada.|
|12 | Mostrado por [QUIT](QUIT_ES)|
|13 y 14 | mostrados por la acción [END](END_ES)|
|15 | El mensaje de la acción [OK](OK_ES).|
|16 | "Pulsa una tecla", el mensaje para la acción [ANYKEY](ANYKEY_ES)|
|17 a 20 | Son los mensaje de la acción [TURNS](TURNS_ES) : Has jugado xx turno(s).|
|21 y 22 | Son los mensajes para la acción  [SCORE](SCORE_ES) : Tu puntuacion es del xx%.|
|23| Mensaje mostrado cuando el jugador trata de quitarse un objeto que no lleva puesto.|
|24| Message used by several [condacts](condacts) to prevent player to do something with an object because he/she is wearing that object|
|25| Message printed when player tries to take an object he/she already has.|
|26| Message printed when trying to get an object out of scope.|
|27| Message printed when trying to get more objects player can get. See [ABILITY](ABILITY) condact and [flag 37](system flags)|
|28| Messsage printed in several situations when the player tries to use to interact with an object he/she doesn't have: You don't have that.|
|29 | Printed when player tries to wear an object he/she is already wearing|
|30 | the positive response expected by [END](END)and [QUIT](QUIT).|
|31 | the negative response expected by [END](END)and [QUIT](QUIT).|
|32 | produced when a screen full of text has appeared (deprecated).|
|33 | (deprecated)|
|34 | (deprecated)|
|35 | displayed when a timeout occurs|
|36| printed when player takes object: you take xxxx|
|37| printed when player wears object: you put xxx on|
|38| printed when player removes object: you take xxx off|
|39| printed when player drops object: you drop xxx |
|40| printed when player tries to wear a non wearable object: you can't put that on|
|41| printed when player tries to remove a non wearable object: you can't take that off||
|42| printed when player tries to remove object but he/she is carrying too many objects already. See [ABILITY](ABILITY) condact and [flag 37](system flags)|
|43| printed when player tries to pick an object, but the weight of the object alone, or its weigth together with carried objects weights exceeds maximum allowed. See [ABILITY](ABILITY) condact and [flag 52](system flags)|
|44| printed when user puts an object into a container: you put xxx in yyy|
|45| printed in several cases when player tries to take some object out of a container but it´s not possible|
|46 | the link between objects when listing continuously|
|47 | the final link between the last two objects when listing|
|48 | the termination of a list of objects (printed by both [LISTOBJ](LISTOBJ) and [LISTAT](LISTAT), so take care.)|
|49| Message show when user tries to do something with an object nor carried.|
|50 | Printed when users tries to remove an object he/she is not wearing|
|51 | the termination for a compound sentence on [PUTIN](PUTIN) / [TAKEOUT](TAKEOUT) (and [AUTOP](AUTOP) / [AUTOT](AUTOT))|
|52 | a final object message|
|53 | message for [LISTAT](LISTAT) action if no objects found.|
|54-60 | used for several save/restore game actions|
|61| (deprecated)|
|62| Like system message 6 but when the parser was unable to understand a single word.|
|63-65|	 Used by [LISTNPC](LISTNPC) condact for listing NPCs.|
|66|	 Used by [LISTAT](LISTAT) to list contents of transparent containers.|
|67|	 Used by [LISTAT](LISTAT) to list objects over a supporter object.|
|68|	 Similar to message 44, but for supporter objects: You put _ on xxxxx.|
|69|	 Similar to message 45, but for supporter objects: You can't take _ from xxxxx.|