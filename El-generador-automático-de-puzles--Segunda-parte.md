## Generador automático de puzles - Parte II

En este segundo artículo pasaremos a explicar como realizar un puzle en el que hay una trampilla que se abre. Hay ciertas diferencias con el puzle anterior que conviene remarcar:

* Al abrir una trampilla damos acceso a una nueva localidad
*Es necesario mantener el control de si la trampilla esta cerrada o no

### El puzle de la trampilla

Como en el caso anterior, lo primero que necesitamos es decidir como va a funcionar el puzle, y esta es la definición: “Para abrir la trampilla el jugador necesitará la llave, por lo cual la orden adecuada para abrirla es [ABRIR TRAMPILLA]“. Además, hay determinadas cosas que están implícitas que conviene detallar:

* Debemos llevar la llave
* Debemos estar en la misma localidad que la trampilla
* La trampilla debe estar cerrada para poder abrirla
* No vamos a pedir al jugador que escriba “ABRIR TRAMPILLA CON LLAVE”. Podríamos hacerlo, pero en este puzle no lo haremos, primero para facilitar la jugabilidad, y segundo porque ya explicamos en el capítulo I cómo realizar comprobación de palabras adicionales.

Vamos a dar por supuesto que las palabras necesarias ya existen en el vocabulario (abrir, trampilla) , y que estamos usando indentificadores de txtpaws, por lo que podremos referirnos a la llave por “oLlave” y a la localidad de la trampilla como “lTrampilla”. Por último, la localidad a la que podemos acceder por la trampilla (que esta en el techo), la llamaremos 'lAtico'.

Además, vamos a necesitar un método de comprobar que la trampilla se encuentra cerrada. Para ello en ngPAWS hay dos maneras:

* Comprobar que la salida correspondiente no existe utilizando el condacto GETEXIT
* Mantener el estado de la trampilla en un flag o bandera

Nosotros vamos a usar la segunda opción, y para ello usaremos el flag 100, que bautizaremos como “fTrampillaAbierta” con txtpaws, y tendrá los siguientes valores:

* Valor 0: La trampilla está cerrada
* Valor 1: La trampilla está abierta

Comencemos...

Al abrir el Generador de Puzles nos  encontramos de nuevo con las tres solapas:

* Condiciones: en esta solapa se marcan las condiciones necesarias para que el puzle pueda ser realizado con éxito por el jugador.

* Acciones: acciones que van a ocurrir cuando el jugador realice el puzle con éxito.

* Generar: aquí están los datos finales del puzle y la ventana donde aparecerá el código que se generará solo.

###Condiciones 

Veamos como rellenamos esta primera pantalla: hemos quedado que el puzle requiere que escribamos “ABRIR TRAMPILLA”, por lo cual vamos a rellenar el campo “Verbo” con “ABRIR”, el campo “Nombre” con “TRAMPILLA”.

Además, hemos quedado en que es necesario tener la llave para poder realizar el puzle, con lo cual vamos a añadir en cualquiera de las condiciones de objeto de la derecha, una restricción de que debamos tener la llave.

Para ello marcamos la primera casilla de “El objeto”, rellenamos el campo de la derecha con “oLlave” y en el desplegable elegimos “Lo llevamos”. Además, escribimos el texto que aparecerá en caso de fallo (si no llevamos la llave). Escribimos “Está cerrada con llave.”

Además, dijimos como condición que para poder abrir la trampillas es que debemos estar en ella localidad de la trampilla, así que añadimos la condición de localidad: marcamos “Ligado a localidad” y ponemos “lTrampilla” en el campo “Localidad”. También ponemos “No veo ninguna trampilla.” en el campo “Texto si no se cumple” (que corresponde al texto a mostrar si no estamos en la localidad).

Por último, vamos a comprobar que la trampilla está cerrada, y para ello vamos a comprobar que el flag oTrampillaAbierta tiene como valor cero.

Para ello marcamos una de las casillas “El flag”, escribimos oTrampillaAbierta en el campo contiguo, y seleccionamos “es igual a” y escribimos 0 (cero) en la casilla de la derecha.

El resultado es algo así:

![Codegen5](http://www.ngpaws.com/wikires/codegen5.png)

### Acciones

Pues bien, ya tenemos todas nuestras condiciones, vamos a pasar a las acciones. Cuando abrimos la trampilla deben pasar dos cosas, siendo la primera bastante obvia y la segunda no tanto:


* La trampilla debe abrirse, por lo que la salida desde lTrampilla a lAtico debe aparecer.
* La trampilla debe ser marcada como “abierta”, por lo que el valor del flag fTrampillaAbierta debe pasar a valer 1. Esto evitará que podamos abrir la trampilla cuando ya lo está.

Pasamos a la siguiente solapa (Acciones) y marcamos la primera casilla “El flag”, escribimos “fTrampillaAbierta” en el campo vacío, seleccionamos “Asignar”, y escribimos “1” en el campo inferior.

Después, marcamos el primer “La conexión”, escribimos ARRIBA en el campo en blanco, seleccionamos “Crear destino” y escribimos debajo “lAtico”.

Bien, tras rellenar esto nos encontraremos con algo como esto:

![Codegen6](http://www.ngpaws.com/wikires/codegen6.png)

Pasamos por último a la solapa “Generar”, en la cual sólo tenemos que dar algunos datos finales: El nombre del puzle (opcional) y el texto que debe salir cuando tenemos éxito.

Ponemos “La trampilla del Atico” en el título, “Usas la llave para abrir la tampilla, dejando abierta la entrada al ático” en el campo de “Texto cuando se tiene éxito”.

Bueno, pues ya lo tenemos todo. Aunque nos quedan las dos opciones comentadas en el capítulo anterior: “Comprobar palabras adicionales para cada opción” y “Comprobar condiciones de flags primero”.

Al no existir palabras adicionales en este puzle la primera opción es indiferente, en cuanto a la segunda la vamos a marcar, y explicaré por qué: Si marcamos dicha opción se comprobará que el flag fTrampillaAbierta vale cero antes de comprobar si llevamos o no llevamos la llave. En este caso nos interesa, porque no tiene sentido que le digamos al jugador que no lleva la llave si la trampilla está abierta, así que marcamos la opción y de ese modo se comprobará primero si la trampilla está abierta, que si llevamos la llave.

Nota: la condición de localidad siempre se comprueba primero, independientemente de lo que marquemos en dicha opción, solo afecta al orden de comprobación de condiciones de flag y de objeto.

A partir de aquí basta con generar el puzle usando el botón "GENERAR" que hay en la parte superior (el que parece un botón de "play" de un reproductor), y de nuevo cortar y pegar, o usar la opción del menú contextual del editor de ngPAWS.
