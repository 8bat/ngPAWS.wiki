In any message in ngPAWS, wether is an object text, location text, message, texts made by [WRITE](WRITE) condact, etc. you can add sequence tags. A sequence tag is a group of special characters that when are about to be printed will be changed into something else.

For instance, we only have a message for taking an object ("You take ") so in order to use that message for any object the message is actually defined as "You take {OREF}", and when is about to be printed that {OREF} is replaced by the description of the object referenced by the current player order.

Please see below for the list of sequence tags avaliable, each one illustrated with an example. Sequence tags can be nested, check below the table to understand what that means.

| SEQUENCE TAG        | DESCRIPTION           |
| ------------- |-------------|
|{URL&#124;http://www.google.com &#124;google}|displays a link to Google with text "google", opens in a different tab|
| {CLASS&#124;testclass&#124;hello} | displays "hello" using the [CSS class](CSS class) "testclass"|
| {STYLE&#124;display:block;margin:3px&#124;hello}| displays "hello" using the CSS inline style "display:block;margin:3px"|
| {INK&#124;red&#124;hello} | displays "hello" using text color red. You can use any CSS color (either color names like red, blue, yellow or RGB described color like #77AA89). For details about color selection see:
http://www.w3schools.com/cssref/css_colornames.asp and http://www.w3schools.com/cssref/css_colors.asp|
| {PAPER&#124;blue&#124;texto} | displays "hello" using blue background color. Same rules for color than on INK applies.|
| {OBJECT&#124;flagno} | El objeto cuyo numero est?en flagno
| {WEIGHT&#124;flagno} | El peso del objeto cuyo numero est?en flagno
| {OLOCATION&#124;flagno} | La localidad actual del objeto cuyo numero est?en flagno
| {LOCATION&#124;flagno} | El texto de la localidad cuyo numero est?en flagno
| {PROCESS&#124;value} | Ejecuta el proceso value
| {OREF} | El objeto referenciado por la frase actual (equivale al tradicional _ de PAWS)
| {ACTION&#124;ex llave&#124;llave} | Crea un link sobre la palabra llave que al hacer click lanza la orden "ex llave"
| {EXTERN&#124;ACCsave()&#124;llave} | Crea un link sobre la palabra llave que al hacer click lanza el JS: ACCsave()
| {RESTART&#124;reiniciar} | Crea un link sobre la palabra "reiniciar" que reinicia el juego
| {TEXTPIC&#124;ppe.jpg} | Incluye la imagen ppe.jpg--  > ojo, la imagen llegar?tal cual (txtpaws no la convierte) por lo que no es ni siquiera necesario hacer el #define
| {HTML&#124;<table border=0></table>} | Mete el HTML tal cual  *** NO DOCUMENTAR **
| {FLAG&#124;38} | Mete el valor del flag. Ojo, hay que poner el flag en numero, no vale con txtpaws