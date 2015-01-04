Bueno, no hay muchas preguntas aún para ngPAWS, así que os dejo las que hay para Superglús, que mas o menos es lo mismo:

### Como añado un gráfico a una localidad?

Al inicio de tu juego añade la linea siguiente para asignar la imagen imgBosque.jpg a la localidad 7:

`##define pic imgBosque.jpg 7`

Luego, añade el fichero imgBosque.jpg a la carpeta "dat" que habrá dentro de la carpeta donde está tu aventura.


### Cuantas localidades, objetos, mensajes, etc.... son soportados por ngPAWS?

Por razones de compatibilidad ngPAWS tiene lo que PAWS en la mayoría de los casos, sin embargo es bastante fácil cambiar estos limites por defecto, si lo necesitas pregunta. Los valores "de fábrica" son:

* Localidades: 252 (252,253, 254 and 255 cannot be used as locations) 
* Mensajes: 2^32
* Mensajes del sistema: 2^32
* Mensajes creados por  [WRITE](WRITE) o [WRITELN](WRITELN) : 2^32
* Palabras de vocabulario: 255 por cada tipo de palabra (nombres, verboss, preposiciones, etc.)
* Objetos: 255

### Puede convertise un juego de PAWS a ngPAWS?

Ver: [Conversión de PAWS a ngPAWS](Conversión de PAWS a ngPAWS)

### Puede convertise un juego de Superglús a ngPAWS?

Ver: [Conversión de Superglús a ngPAWS](Conversión de Superglús a ngPAWS)


### Vas a crear un GUI para linux?

Puede.
