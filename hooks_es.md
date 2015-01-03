Los hooks (ganchos) son la manera que da ngPAWS para que los autores de librerías plugin enganchen con determinadaos procesos internos de ngPAWS.

Por ejemplo, digamos que tenemos un plugin que permite manejar atributos para las localidades (como los que vienen de base para los objetos). Probablemente la librería incluirá algún tipo de locationAttributes[] array, y también un locationAttributes_start[] para guardar los estados originales. En fin, que tenemos unos datos que hacen que las cosas funcionen como se espera, pero ahora cuando vamos a grabar la partida, queremos que esos datos se graben, para que al cargar la partida todo quede como estaba.

Hay un hook que ocurre justo antes de grabar partida, y otro justo antes de cargarla. Estan hechos para que el autor de librerías se enganche ahí, y meta en el savegame o saque lo que quiera.

Los hooks son funciones que ocurren en algun momento del runtime de ngPAWS y cuya implementación por defecto no hace nada, pero si el autor de librerías reemplaza la funcion por una suya, pues se ejecutará el código que él/ella ponga.

Para reemplazar un hook, una librería plugin puede simplemente reemplazar dicha función, por ejemplo:

```
var old_writeHook = h_writeText;

var h_writeText = function (text)
{
	return text.toUpperCase();
	old_writeHook();
}
``` 

h_writeText es un hook que ocurre cada vez que ngPAWS va a escribir texto en pantalla. Por defecto recibe el texto a escribir, y devuelve el mismo. En esta implementacion sin embargo cambia todo el texto a mayúsculas. Una librería plugin que simplemente contuviera el código de arriba, haría que todo el juego saliera en mayúsculas, sin cambiar nada en los fuentes.

Este sistema podría tener otras utilidades, como reemplazar "cuchillo" por "cuchillo ensangrentado" siempre que el flag tal valga tal (por ejemplo tras matar algun orco perdido), o incluso implementar un sistema anti palabrotas (de modo que aunque el autor escribiera alguna palabra malsonante, o incluso el jugador la tecleara, al escribirla ngPAWS la sustituyera por ***** o similar).


### Los hooks

**var h_init = function()**

Es llamado al principio de la función start() que se ejecuta cuando el juego arranca o reinicia.

**var h_post =  function()**

Es llamado al final de la función start() que se ejecuta cuando el juego arranca o reinicia.

**var h_writeText =  function (text)**

Es llamado cuando el sistema va a escribir cualquier texto, recibe el texto y debe retornar lo que debe escribirse (por defecto devuelve lo mismo que recibe).

**h_playerOrder = function(player_order)**

Es llamado cada vez que el jugador teclea una orden, y debe retornar un texto. Por defecto devuelve el mismo pero podría utilizarse para cambiar la ordenes del autor (imagina por ejemplo que el jugador está poseido, y aunque escriba "MATAR BRUJO" la orden escrita sea "MATAR AMIGOS").

**var h_description_init =  function ()**

Es llamada cada vez que una localidad es descrita, justo después de escribir el texto de localidad.

**var h_description_post = function()**

Es llamada cada vez que una localidad es descrita, justo después de ejecutar el proceso 1.

**var h_saveGame = function(savegame_object)**

Es llamada cuando el objeto "savegame" es creado, para que sea posible añadirle propiedades personalizadas antes de ser grabado. Debe devolver dicho objeto (por defecto lo devuelve sin modificarlo).


`savegame_object.locationsAttributes = locationsAttributes;`

**var h_restoreGame = function(savegame_object)**

Se llama tras restaurar todos los parámetros estándar de un "savegame", para permitir que se restauren parámetros personalizados. 

**var h_invalidOrder = function(player_order)**

Es lamada cada vez que el usuario escribe algo imposible de entender. Un buen uso de este gancho podría ser hacer una llamda ajax a un servidor que permita recopilar que frases escriben los usuarios y así sacar una versión mejorada del juego. 

**var h_sequencetag = function (tagparams)**

Es llamado cada vez que un [tag de secuencia](tag de secuencia) escrito por el autor es desconocido, como última oportunidad para que un sistema externo realice una implementación del mismo. EL parámetro tagparams recibe un array con los parámetros del tag, por ejemplo {SUMFLAGS|12|23} enviará ['SUMFLAGS','12','13']. Hay una librería hook en la carpeta sample plugins que es mucho mejor que cualquier documentación.

**var h_keydown = function (event)**

Este hook es llamado cada vez que se pulsa una tecla, por lo que es muy potente y puede permitir a un plugin hacer muchas cosas. Notese que es llamado cada vez que se pulsa una tecla, incluso en el input del jugador. El dato recibido es el típico evento recibido en javascript en un "onkeydown", por ejemplo event.keyCode contendrá el código de la tecla pulsada.

**var h_code = function (str)**

This is a special hook as is the back link from reponse/processes code to javascript. It is colled whenever the writer enters the [HOOK](HOOK) condact in the code, followed by the string parameter that the writer types (i.e. if writer types HOOK "HELLO" the hook will be called with parameter "HELLO"). It can be used in library plugins, in order to implemente some default responses or behaviour within the response table or process tables. For instance a library that implements a way to mix objects that are liquids, may develop their own response table entries in javascript actions via this hook. Please notice that there is already several calls to this HOOK feature in the start database:

* HOOK "RESPONSE_START" -> At the beginning of the response table
* HOOK "RESPONSE_USER" -> At the point in response table where the writer reponses are entered
* HOOK "RESPONSE_DEFAULT_START" -> At the point in the reponse table where the default reponses start
* HOOK "RESPONSE_DEFAULT_END" -> At the end of the reponse table (after the default reponses)
* HOOK "PRO1" -> At the start of process 1
* HOOK "PRO2" -> At the start of process 2

Please notice that though there are some predefined code hooks in the start database, the writer or a programmer colleague can enter their own javascript code anywhere just by calling HOOK "something" and provide an implementation in the h_code hook. Though that can be also done using the [EXTERN](EXTERN) condact, the HOOK condact is more powerful.

### Chaining hooks

It is possible to chain several hook calls so different libraries can, for instance, make a change to the output in h_writeText. The trick is allways calling the previous hook from the new hook, as it is done in the sample above, and use global vars to keep that information (old_writeHook  in the sample above).

