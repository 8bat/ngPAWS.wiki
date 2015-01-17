### Textos de los objetos

Primero empezamos por definir los textos de los objetos. En el apartado "Objects" (Objetos, OTX si no usamos el editor de ngPAWS) ponemos lo siguiente:

```
\0 
unas llaves
\1
un cuchillo
\2
una mesa
\3
una mochila
\4
un sombrero
```

Además, es recomendable que en el apartado "Definitions" (Definiciones, o al principio del fichero .txp si no usamos el editor de ngPAWS) añadamos unas lineas semejante a estas por cada localidad:

```
#define obj oLlaves 0
#define obj oCuchillo  1
#define obj oMesa 2
#define obj oMochila 3
#define obj oSombrero 4
```

Así después cada vez que queramos hacer referencia al objeto chuchillo  (que sería el objeto 1) lo haremos poniendo oCuchillo en lugar de 1 (que es más difícil de recordar).

### Vocabulario

Cada objeto necesita un nombre por el que referirnos a él, para lo cual tenemos que añadirlo como tal en la solapa Vocabulary (Vocabulario, VOC si no usas en editor de ngPAWS). Buscamos la última palabra añadida como "noun" y añadimos detrás una palabra "nombre" para cada objeto:

```
LLAVES 51 noun
CUCHILLO 52 noun
MESA 53 noun
MOCHILA 54 noun
SOMBRERO 55 noun
```

Como veis le ponemos un número diferente a cada uno. Si queremos podemos poner dos palabras del mismo tipo con el mismo número, en cuyo caso serían consideradas sinónimas y daría lo mismo escribir una que otra. Por ejemplo si añadimos esto daría lo mismo que el jugador escribiera "sombrero" que "gorro":

```
GORRO 55 noun
```

También podemos definir adjetivos para los objetos (blanco, amarillo, grande, pesado, etc.), pero en general no deberíais hacerlos salvo que sea necesario para diferenciar dos objetos con igual nombre (por ejemplo la caja amarilla y la caja roja, o la espada pequeña y la espada grande).

```
ROJA 11 adjective
BLANCA 12 adjective
```
De la misma manera, podemos crear sinónimos:

```
COLORADA 11 adjective
```


### Datos de objetos
