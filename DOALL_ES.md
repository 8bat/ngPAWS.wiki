**DOALL locno+**

Esta potente acción permite la implementación de órdenes con "TODO" (COGER TODO, DEJAR TODO, etc.)


1. Se intenta encontrar un objeto en la localida locno. Si no encuentra se cancela el DOALL y se ejecuta [[DONE|DONE_ES]].

2. El número de objeto es convertido en el nombre de la sentencia lógica, y el adjetivo si lo tiene, usando los dato de la tabla de objetos. Si la frase tuviera un segundo nombre (y adjetivo) y justo fueran los encontrados, pasaríamos al punto 1 de nuevo (esto implementa el DEJAR TODO EXCEPTO XXXXX).

3 - La siguiente ntrada es considerado, esto efectivamente convierte una frase "VERBO TODO" en "VERBO OBJETO", que después es procesada por el parser como si el jugador la hubiera tecleado. Notese que ningun condacto situado tras el DOALL en la misma entrada se ejecutará jamás.

4 - Cuando se termina la tabla de procesos (o respuestas) si el DOALL está aún activo (es decir, no ha sido cancelado por una acción)la atención de ngPAWS vuelve al punto donde el condacto DOALL está en el paso 1; con la búsqueda de objetos continuando desde el siguiente objeto.
