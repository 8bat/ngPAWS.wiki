Antes de nada algunos apuntes:

* PAWS usaba solo 5 caracteres para reconocer las palabras, mientras que ngpaws usa 10.

* Algunos juegos de ZX Spectrum, al quedarse sin mensajes, usaron los mensajes del sistema sobrantes. Tanto PAW para pC como Superglús añadieron nuevos mensajes al PAW original, y ngwpas aún añade más. Esto puede crear conflictos.

* PAWS no soportaba tantos atributos de objetos como ngPAWS, por lo que todo lo que afecte a los atributos antiguos, especialmente el de luz puede verse afectado. En especial si se hace referencia al flag que mantenía los datos de atributos de objeto, habrá algo muy diferente. 

* PAWS no tenía un atributo para luz de objetos especificamente, simplemente el objeto 0 era la única fuente de luz, y llevaba el atributo implicito. 

* Algunos condactos no hacen nada porque no tienen sentido en el contexto de ngpaws, especialmente todos los relacionados con control de la pantalla  (PROTECT, SAVEAT, BACKAT) o colores (INK, PAPER, BORDER, etc.). Además, hay otros condactos que pueden no funcionar porque han cambiado sus parámetros (BEEP). Tienes información sobre todo esto en el artículo [Compatibilidad hacia atrás](Compatibilidad hacia atrás). 

* Date cuenta que al portar un juego de Spectrum a ngPAWS, la elaborada base de datos de inicio de ngAPAWS no será incluida. Por ello las respuestas a muchas acciones pueden no estar, y aunque la existencia de muchos "no puedes hacer eso" es mas o menos normal en un juego de Spectrum, para los estándares actuales es muy pobre. Se recomienda hacer una mezcla del código original con la librería base de ngPAWS, pero claro, eso es otro reto.

### Conversión paso a paso

* **Herramientas necesarias**

inPAWS (http://inpaws.speccy.org/Descargas.html)

* **Snapshot for the original Spectrum game**

Cualquier formato que inPAWS pueda leer (por ejemplo SNA)

* **Convirtiendo a inPAWS**

Con el ejecuable de inPAWS y el SNA en al misma carpeta ejecutar:

`inpaws e fichero.sna -o fichero.inp`

Obtendremos el fichero "fichero.inp".

* **Arreglando caracteres extraños** (para aventuras en español)

Si nuestro juego no está en inglés, es posible que tuviera vocales acentuadas u otros símbolos especiales (como la Ñ o la Ç) que aparezcan mal. Esto ocurre porque Spectrum no tenía vocales acentuadas, y cada juego usaba unos caracteres especiales paar representarlas. Para la mayoría de juegos españoles añadir esto al principio del fichero ffichero.inp lo arreglará, si no es así tendréis que revisarlo caracter por caracter:

```
SUBCHAR "@" "á";
SUBCHAR "#" "é";
SUBCHAR "$" "í";
SUBCHAR "%" "ó";
SUBCHAR "&" "ú";
SUBCHAR "|" "ñ";
SUBCHAR "[" "¡";
SUBCHAR "]" "¿";
```

* **Arreglando el vocabulario**

Como PAWS solo reconocía 5 caracteres pero ngPAWS necesit 10, es necesario alargar las palabras que tengan más de 5 letras hasta su longitud real o hasta 10 caracteres (lo que ocurra entes)

* No arregles las palabras excepto si es necesario, simplemente añade sinónimos con el mismo número y tipo de palabra. Esto es así porque a veces la palabra es también usada en los procesos, y si reemplazas la version corta (CALEN) por la larga (CALENDARIO) al final dará error donde ponía "MIRAR CALEN". Solo reemplazalas si hacerlo genera una ambigüedad.

* Si estás convirtiendo un juego en español, o cualquier otro idioma donde la conjugación del verbo difiere en imperativo e infinitico, asegúrate de añadir ambos:  (por ejemplo para EMPUJ deberás añadir EMPUJAR y EMPUJA).

* Si no estás conpletamente seguro de una palabra (5 letras no te permiten reconocerlas)trata de encontrarla ene l fichero inp, probablemente hay una referencia a ella en  e código. También puedes mirar el tipo de palabra (probablemente saber si es un nombre, verbo, adjetivo, etc. puede ayudar)

* **Fixing system messages**

ngPAWS uses more system messages than original PAWS, that may produce two side effects we have to fix:

* A PAWS game will contain less than 66 system messages, ngPAWS needs to have at least those 66 messages (0-67). You can take the extra messages from ngPAWS start database.

* Due to PAWS limits, some spectrum developers where using system messages as user messages (cause they ran out of user messages). If messages 54 and above are used by your game, and ngPAWS use those messages (54-67) as system messages, a conflict arises. You will need to move all system messages from 54 and above, and then look for all calls to [SYSMESS](SYSMESS) condact and patch the parameter as well.

* **Getting the code.txp file**

Once we have patched our file.inp file properly, we can export to ngPAWS format using inpaws again this way:

`inpaws ct file.inp`

That will return a file named file.inp.txp that we should rename as code.txp and use it as source for our game.

* **Patching the code.txp file**

You need to check the line that starts with /STX and remove the comment just after (so the line only contains /STX)

* **Things to check**

Now that we have our game as code.txp, is time to check the game. Please have a look at the [Backwards compatibility](Backwards compatibility) tables. 

Apart of that general information, you will need to take special care with:

* ANYKEY condact: it was difficult to implement in javascript so it is a little tricky. Try to check every use of it and if i doesn't work at some place considre replacing it it with [BLOCK](BLOCK).

* Other condacts to check specially are:

  * [BEEP](BEEP) (changes parameters)
  * [GRAPHIC](GRAPHIC)(changes parameters and utility)
  * [EXTERN](EXTERN) (check what it is for if you don't know and you will understand how difficult is to fix it)

* There are also other condacts that won't do anything, but you there won't be any warning  (at least not too much): [INPUT](INPUT), [SAVEAT](SAVEAT), [BACKAT](BACKAT), [PRINTAT](PRINTAT), [RESET](RESET),[PROMPT](PROMPT), [PROTECT](PROTECT), [LINE](LINE), [MODE](MODE), [CHARSET](CHARSET),[BORDER](BORDER), [INK](INK), [PAPER](PAPER) and [TIME](TIME).

* Any process that check flags 56 or 57 will be wrong as flags 56 and 57 now contains also the object attributes but in a different way.

*ngPAWS uses flag 12 as system flag. If the game was using flag 12 for some other use, there will be a conflict and you will have to fix it.

* **Graphics**

You can extract images from snapshots using PAWGR utility (http://www.caad.es/modulos.php?modulo=descarga&id=588) (page is in spanish, but tool is in english)

Please notice that images will be really small (256x192) and will save the whole Spectrum screen (so the bottom will many times be blank). I suggest using them as base for new images (larger, more colors, etc.)