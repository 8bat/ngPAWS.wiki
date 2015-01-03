Algunas veces cuando creamos un nuevo juego, algo no funciona como debería. Para que el autor pueda comprobar que funciona mal, algunos sistemas de creación de aventuras tiene lo que se denomina depurador o debugger. ngPAWS usa navegadores para ejecutar juegos, y tenemos suerte, dado que los mejores navegadores incluyen una consola javascript.

No voy a explicar como funciona la consola Javscript, pero os facilito algunos enlaces. Por otro lado, os contaré que variables de javascript convienen los flags, objetos, conexiones, etc. de modo que podáis comprobar cuando sea necesario.

Links interesante:

* [Chrome console] (https://developers.google.com/chrome-developer-tools/docs/console)
* [Firefox console] (https://developer.mozilla.org/en-US/docs/Tools/Web_Console)
* [Internet Explorer] (http://msdn.microsoft.com/es-es/library/gg589507(v=vs.85).aspx)


### Variables internas de ngPAWS

* Encontrarás los flasgs en la el array flags[] 
* Encontrarás la última orden del jugador en la variable last_player_order.
* Encontrarás el resto de órdenes del jugador en player_order_buffer.
* Encontrarás información sobre los sonidos siendo reproducidos en el array soundChannels[] y el numero de iteraciones pendientes en soundLoopCount[].
* Las conexiones están en el array connections[] array, y las conexiones iniciales en connections_start[]
* Los recursos multimedia están en el array resources[].
* Las localidades de los objetos están en objectsLocation[] , y las iniciales en objectsLocation_start[].
* Los pesos de objetos están en objectsWeight[] y los pesos iniciales en objectsWeight_start[] .
* Los atributos de objeto están en objectsAttrLO[] y objectsAttrHI[], los iniciales en  objectsAttrLO_start[] and objectsAttrHI_start[] . LO es para los atributos 0 a 31 y  HI para 32 a 63.

Para hacer el check más habitual al hacer debug en una aventura (comprobar el valor de un flag) simplemente escribe esto en la consola:

```
flags[28]
```

Para cambiar el valor de un flag:

```
flags[34]=7
```

Ten en cuenta que la consola no sabe de los identificadores [txtpaws] (txtpaws_es) por lo que siempre tendrás que usar el número para todo (objetos, flags, localidades, etc.)


