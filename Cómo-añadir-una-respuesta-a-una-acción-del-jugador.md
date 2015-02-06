**_Quiero que si el jugador escribe tal pase cual..._**

Si quieres añadir una respuesta a una frase del jugador, deberás añadirla en la tabla de respuestas (RES), en la cual te encontrarás ya un montón de respuestas que están "precocinadas" para que no tengas tú que poner las respuestas para las acciones más comunes. Para añadir tus propias respuestas solo tienes que buscar en esa sección un sitio donde pone "Aquí puedes añadir tus propias respuestas",  y escribir debajo de eso.

Una respuesta puede ser a una frase con un verbo (COCINAR) o con verbo + nombre (COCINAR HUEVOS). Pongamos por ejemplo que queremos dar una respuesta a "COCINAR HUEVOS", ponemos lo siguiente:

```
COCINAR HUEVOS
 WRITELN "Te pones a cocinar y haces un par de huevos fritos."
 DONE
```

Como veis, primero ponemos la frase que queremos que diga el jugador, y después ponemos unas órdenes ([[condactos]]). En concreto [[WRITELN|WRITELN_ES]] escribe el texto entre comillas y [[DONE|DONE_ES]] le dice al parser que ya está contestado el jugador, que ya no tiene que mirar más a ver si hay otra respuesta.

**_Pero... ¿y si el jugador no lleva los huevos?_**

Pues para eso hay otro condacto, una condición, llamada [[CARRIED|CARRIED_ES]]:

```
COCINAR HUEVOS
 CARRIED oHuevos
 WRITELN "Te pones a cocinar y haces un par de huevos fritos."
 DONE
```

Ahora pasará lo mismo, pero [[CARRIED|CARRIED_ES]] es una condición que solo se cumple si el jugador lleva el objeto correspondiente, y si no se cumple, ninguna de las órdenes que hay detrás (WRITELN y DONE) se ejecutarán, y como consecuencia ni se escribirá el texto, ni se marcará la frase como contestada, con lo cual al final el jugador verá el mensaje "No puedes hacer eso".

**_Pues he puesto eso pero me dice que no entiende la palabra COCINAR_**

Eso es porque como cuando [[definíamos los objetos|Cómo definir objetos para las aventuras]], es necesario añadir tanto COCINAR como HUEVOS al vocabulario.