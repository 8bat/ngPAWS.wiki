En cualquier mensaje de nfPAWS, independientemente si es un texto de localidad, objeto, mensaje, textos ecritos con [WRITE](WRITE_ES), etc. se pueden incluir tags de secuencia. Un tag de secuencia es un grupo de caracteres especials que cuando van a ser escritos se convierten en otra cosa.

Por ejemplo, solo tenemos un mensaje para cuando se va a tomar un objeto ("Tomas "), pero ese mensaje esta en realidad definido como "Tomas {OREF}.", y cuando va a ser impreso ese {OREF} es sustituido por la descripción del objeto referenciado por la sentencia actual. Así, si pusimos "TOMAR LLAVE" el objeto referenciado es la llave, y la descripción de la llave es "una llave" por lo que el mensaje escrito es "Tomas una llave."

Aquí hay una tabla con las diferentes tags de secuencia disponibles, cada una ilustrada con un ejemplo. Los tags de secuencia pueden ser anidados, sigue leyendo para entender qué quiere decir eso:

| TAG DE SECUENCIA        | DESCRIPCION           |
| ------------- |-------------|
|{URL&#124;http://www.google.com &#124;google}|muestra un link a Google con el texto "google", es abre en otra pestaña o ventana del navegador|
| {CLASS&#124;testclass&#124;hola} | mustra el texto "hola" usando la clase css "testclass" |
| {STYLE&#124;display:block;margin:3px&#124;hola}| muestra el texto "hola" usando CSS inline "display:block;margin:3px"|
| {INK&#124;red&#124;hola} | muestra el texto "hola" usando el color rojo. Puedes usar cualquier color CSS (tnto usando nombres de color como red, blue, yellow o usando un color descrito mediante RGB como #77AA89). Para dealles sobre los colores en HTML/CSS ver: http://www.w3schools.com/cssref/css_colornames.asp y http://www.w3schools.com/cssref/css_colors.asp|
| {PAPER&#124;blue&#124;texto} | similar a INK pero para el color de fondo|
| {FLAG&#124;38} | displays flag flagno value .|
| {OREF} | Muestra el objeto referenciado por la orden del jugador actual. Por compatibilidad hacia atras con PAWS también puede usarse el caracter subrayado '_' pero no se recomienda.|
| {OBJECT&#124;flagno} | Muestra el objeto referenciado por el contenido del flag flagno. Notese que debe expresarse por el número (no pueden usarse identificadores [txtpaws](txtpaws_es)). {OREF} is es un atajo para poner {OBJECT&#124;51} , dado que el flag 51 contiene el número de objeto referenciado por la sentencia actual|
| {WEIGHT&#124;flagno} | muestra el peso del objeto referenciado por el flag flagno|
| {OLOCATION&#124;flagno} | muestra la localidad actual del del objeto referenciado por el flag flagno|
| {LOCATION&#124;flagno} | muestra la descripcion de la localidad actual del objeto referenciado por el flag flagno|
| {MESSAGE&#124;flagno} | muestra el mensaje referenciado por el flag flagno|
| {SYSMESS&#124;flagno} | muestra el mensaje del sistema del objeto referenciado por el flag flagno|
| {TEXTPIC&#124;ejemplo.jpg&#124;orientation} | muestra la imagen ejemplo.jpg. La imagen debe estar en la carpeta "dat". Ver [TEXTPIC](TEXTPIC_ES) para entender el parámetro "orientacion"|
| {ACTION&#124;examinar llave&#124;llave} | Muestra el texto "llave" con un link que hace que cuando se hace click automáticamente se ejecute la acción "examina llave".|
| {RESTART&#124;reiniciar} | Muestra un link con el texto "reiniciar" que al pulsarlo se reinicia el juego|
| {PROCESS&#124;valor} | Ejecuta el proceso de número "valor". Tengase en cuenta que no es recomendable que el proceso imprima ningún texto dardo que será mostrado antes de que el mensaje que contenía el tag de secuencia es escrito. El uso habitual de esta acción es asegurarse de que cada vez que un determinado mensaje es escrito alguna acción es ejecutada también.|
| {EXTERN&#124;ACCsave()&#124;GRABAR} | muestra un linke "GRABAR" que lanza el javascript "ACCSave()". Si sabes como funciona javscript puedes poner cualquier código para ser ejecutado al lanzar el link, o puedes añadir nuevas funcionalidades usando librerias (ver [ampliando ngPAWS](ampliando ngPAWS))|
| {OPRO}| It's replaced by the pronoun that may referr the currently referenced object. In general is used for sentences like "You don't think punching {OPRO} is a good idea", where {OPRO} would be replaced by him/her/it/them depending on [object attributes](object attributes) (aMale, aFemale/aNeuter/aPlural).

Notes:

* Sequence tags can be nested, what means if for instance we want yellow background and red text we can do:

{PAPER|yellow|{INK|red|hello}} that is nesting {INK|red|hello} into  {PAPER|yellow|_____}.

* If you know how to program in javascript (or someone else can help you), you can create your own sequence tags. Plase see the [hooks](hooks) section in order to know how.

