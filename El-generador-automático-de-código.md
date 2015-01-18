### Creando puzzles sin programar con ngPAWS

Este artículo pretende ilustrar cómo conseguir, por medio del Generador de Código de ngPAWS, programar puzzles para nuestra aventura, sin programar. Para ello pondremos dos ejemplos en dos capítulos: como extraer un refresco de una máquina de refrescos, y como abrir una trampilla que está cerrada con llave.

El puzzle del refresco

Bien, lo primero que necesitamos es decidir como va a funcionar el puzzle, y esta es la definición: “El jugador deberá introducir o meter una moneda en la ranura de la maquina, por lo cual, el modo de resolver el puzzle será [METER MONEDA EN RANURA]. “. Bien, esto es la definición del puzzle, pero hay determinadas cosas que están implícitas que conviene detallar:

1)	Debemos llevar la moneda
2)	Debemos estar en la misma localidad de la máquina para poder usarla

Vamos a dar por supuesto que las palabras necesarias ya existen en el vocabulario (meter, introducir, ranura, moneda, refresco), que “meter” es sinónimo de “introducir”, y que estamos usando identificadores de txtpaws para los objetos, por lo que podremos referirnos a la moneda por “oMoneda”, al refresco como “oRefresco”  y a la localidad de la maquina como “lMaquina”.

Al abrir el Generador de Código nos  encontramos con una ventana que tiene tres solapas (con las paginas en el lado izquierdo):  

1)	Condiciones: en esta solapa se marcan las condiciones necesarias para que el puzzle pueda ser realizado con éxito por el jugador.
2)	Acciones: acciones que van a ocurrir cuando el jugador realice el puzzle con éxito.
3)	Generar: aquí están los datos finales del puzzle y la ventana donde aparecerá el código que se generará solo.

Pues bien, vamos allá, abrimos el Generador de Código (menú Herramientas) y nos encontramos con esta pantalla:

![Codegen1](http://www.ngpaws.com/wikires/codegen1.png)

Veamos como rellenamos esta primera pantalla: hemos quedado que el puzzle requiere que escribamos “METER MONEDA EN RANURA”, por lo cual vamos a rellenar el campo “Verbo” con “METER”, el campo “Nombre” con “MONEDA”, el campo preposición con “EN” y el campo “Otro nombre” con “RANURA”. Para rellenar las dos últimas opciones hay que marcar primero la casilla de “Requiere preposición” y “Requiere 2º nombre”.

Además, hemos quedado en que es necesario tener la moneda para poder realizar el puzzle, con lo cual vamos a añadir en cualquiera de las condiciones de objeto de la derecha, una restricción de que debamos tener la moneda.

Para ello marcamos la primera casilla de “El objeto”, rellenamos el campo de la derecha con “oMoneda” y en el desplegable elegimos “Lo llevamos”. Además, escribimos el texto que aparecerá en caso de fallo (si no llevamos la moneda). Escribimos “¿Qué moneda?”

Por último, dijimos como condición que para poder meter la moneda en la máquina es requisito indispensable que estemos en ella localidad de la máquina, así que añadimos la condición de localidad: marcamos “Ligado a localidad” y ponemos “lMaquina” en el campo “Localidad”. También ponemos “¿Dónde quieres meter la moneda?” en el campo “Texto cuando falla” (que corresponde al texto a mostrar si no estamos en la localidad).

El resultado es algo así:

![Codegen2](http://www.ngpaws.com/wikires/codegen2.png)

Obviamente, si no estamos usando identificadores de txtpaws siempre podemos poner el número de localidad en el campo “Localidad” y el número de objeto en el campo de objeto.

Pues bien, ya tenemos todas nuestras condiciones, vamos a pasar a las acciones. Cuando metemos la moneda y por tanto hay éxitoen el puzzle lo que tiene que pasar son dos cosas:

1)	La moneda debe desaparecer
2)	El refresco debe aparecer

Pasamos a la siguiente solapa (Acciones) y marcamos la primera casilla “El objeto”, escribimos “oMoneda” en el campo vacío, y marcamos “Desaparece”. Después, marcamos la siguiente casilla “El objeto”, escribimos “oRefresco” y marcamos “Aparece”.

Marcando “Aparece” el objeto aparecerá en la habitación, si queremos que el objeto aparezca en el inventario del jugador deberemos marcar “Aparece en la localidad” y escribir “254” en el campo vacío. Obviamente para otros puzzles se puede hacer perfectamente que un objeto aparezca en cualquier otra localidad (por ejemplo en una aventura con escenarios tipo Indiana Jones podemos encontrarnos con una palanca en un pasadizo que al activarla haga aparecer un objeto en otra estancia de las catacumbas).

Bien, tras rellenar esto nos encontraremos con algo como esto:

Pasamos por último a la solapa “Generar”, en la cual sólo tenemos que dar algunos datos finales: El nombre del puzzle (opcional) y el texto que debe salir cuando tenemos éxito.

Ponemos “La maquina de refrescos” en el título, “Metes la moneda en la ranura y tras algunos ruidos internos la maquina deposita un refresco en su bandeja” en el campo de “Texto cuando se tiene éxito”.

Bueno, pues ya lo tenemos todo. Aunque en esta última solapa podemos ver dos opciones más: “Comprobar palabras adicionales para cada opción” y “Comprobar condiciones de flags primero”. Puesto que en este puzzle no tenemos condiciones de flags ni hemos explicado lo que es, de momento ignoramos la segunda, pero vamos a explicar qué significa la primera: Palabras adicionales son aquellas que van más allá de la simple frase VERBO+NOMBRE. Como se puede ver, en nuestro puzzle tenemos como adicional “EN RANURA”. Si marcamos la opción se comprobaran estas palabras también en las opciones de fallo, lo cual quiere decir que sólo llegaremos a decir “¿Que moneda?” o “¿Donde quieres meter la moneda?” en caso de que el jugador haya puesto la frase completa, no solamente “METER MONEDA”. En nuestro nos interesa que esto sea así, así que lo marcamos.


Pues bien, basta ahora con pulsar en el botón con el triángulo verde (dale al play) y obtendremos en la caja de código, el código necesario que podemos cortar y pegar en nuestra tabla de respuestas. Ya tenemos el puzzle sin teclear una sola línea de código:


Nota: En el generador de código existe un bug por el cual el título del puzzle, que debería salir como un comentario (tal y como se en la última imagen) sale como texto normal, porque le faltan los signos de punto y como al principio de línea. La solución es añadir dichos punto y coma, o bien eliminar dichas líneas.

Nota: Los pantallazos mostrados en el artículo son de la futura versión del generador de código corriendo en linux, por eso el diferente aspecto de algunos componentes, pero en definitiva es lo mismo.

Grabando Puzzles

El generador de código de Superglús permite grabar los puzzles una vez que los tenemos hechos. Esto sirve para poder recuperar los datos que generan el código si en el futuro queremos cambiar algo, puesto que no es posible recuperarlo desde el código ya generado. Por eso, si en el futuro decidierais cambiar la moneda por un billete, es bastante recomendable poder recuperar los formularios rellenados en lugar de tener que escribir todo de nuevo.

Además, existen multitud de puzzles que son muy similares y pueden ser generados con facilidad a partir de otros con solo cambiar algunas cosas, con o cual es posible cargar un puzzle, modificar algunas cosas, y volverlo a grabar con otro nombre (generando además el código de este segundo puzzle).

En el siguiente capítulo veremos un puzzle ligeramente más complejo, en el cual se hace uso de condiciones de flags y acciones de salidas.


Este artículo está sujeto a la licencia "Reconocimiento-Compartir bajo la misma licencia 3.0 ó 2.5" de Creative Commons.