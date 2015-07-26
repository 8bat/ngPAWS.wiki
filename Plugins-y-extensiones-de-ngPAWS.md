Hay varias extensiones para ngPAWS que pueden añadirse a tus juegos/historias y facilitan nuevos condactos, secuencias de escape o funcionalidades. Para entender como funcionan, cada una tiene sus instrucciones, pero para saber como instalarlas, puedes hacer una de estas dos cosas:

1) Copia los ficheros .jsp del plugin/extensión en la carpeta "jsl" que encontrarás donde instalaste ngPAWS. Hacer eso hará que la extensión esté disponible para todos los juegos que crees, es cómodo pero ten en cuenta que se añadira a todos ocupando espacio aunque no la uses.

2) Ir a la carpeta de tu juego, crear una carpeta "jsl"  dentro del mismo, y poner ahí los .jps. Eso hará que la extensión se pueda usar solo para ese juego.

### Extensiones conocidas

* [Descripciones de objeto largas por Uto](https://github.com/Utodev/ngPAWS/tree/master/plugins/longdescription_lib): permite  definir la descripción larga de un objeto en la solapa de objetos, de modo que el autor no tenga que programar los "examinar" de cada objeto, sino que se haga automático.
* [Stacks/Queues por Uto](https://github.com/Utodev/ngPAWS/tree/master/plugins/stack_queue_lib): Define estructuras como pilas y colas, útiles sobre todo para manejo de recorridos de PSI, guardar datos, etc.
* [Sets por Uto](https://github.com/Utodev/ngPAWS/tree/master/plugins/sets_lib): Define la estructura "conjunto", en la que se pueden añadir numeros, sacarlos, y comprobar si los números están dentro o no.
* [Location attributes por Uto](https://github.com/Utodev/ngPAWS/tree/master/plugins/loc_attributes): Facilita atributos de localidad, similares a los atributos de objeto, junto con una serie de condactos para manejarlos (LZERO, LNOTZERO, LSET, LCLEAR, LNEG and LINIT). Requiere ngPAWS beta 9 o superior.
* [Condacts sequence tags por Uto](https://github.com/Utodev/ngPAWS/tree/master/plugins/condact_sequence_lib): Facilita un modo por el que determinados [[condactos]] acción pueden ser incluidos en mensajes o mensajes del sistema como [[tags de secuencia]], de modo que son ejecutados cuando el mensaje es imprimido.