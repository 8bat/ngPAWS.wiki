In any message in ngPAWS, wether is an object text, location text, message, texts made by [WRITE](WRITE) condact, etc. you can add sequence tags. A sequence tag is a group of special characters that when are about to be printed will be changed into something else.

For instance, we only have a message for taking an object ("You take ") so in order to use that message for any object the message is actually defined as "You take {OREF}", and when is about to be printed that {OREF} is replaced by the description of the object referenced by the current player order.

Please see below for the list of sequence tags avaliable, each one illustrated with an example. Sequence tags can be nested, check below the table to understand what that means.

| SEQUENCE TAG        | DESCRIPTION           |
| ------------- |-------------|
|{URL\|http://www.google.com\|google}|displays a link to www.google.com with text "google", opens in a different tab|

// {CLASS|prueba|texto} --> <span class="prueba">texto</span>
// {STYLE|display:block;margin:3px|tetxo} <span style="display:block;margin:3px">texto</span>
// {INK|red|texto} --> <span style="color:red">texto</span>
// {INK|#FF00AA|texto} --> <span style="color:#FF00AA">texto</span>
// {PAPER|blue|texto} --> <span style="background-color:blue">texto</span>
// {OBJECT|flagno} --> El objeto cuyo numero est?en flagno
// {WEIGHT|flagno} --> El peso del objeto cuyo numero est?en flagno
// {OLOCATION|flagno} --> La localidad actual del objeto cuyo numero est?en flagno
// {LOCATION|flagno} --> El texto de la localidad cuyo numero est?en flagno
// {PROCESS|value} --> Ejecuta el proceso value
// {OREF} --> El objeto referenciado por la frase actual (equivale al tradicional _ de PAWS)
// {ACTION|ex llave|llave} --> Crea un link sobre la palabra llave que al hacer click lanza la orden "ex llave"
// {EXTERN|ACCsave()|llave} --> Crea un link sobre la palabra llave que al hacer click lanza el JS: ACCsave()
// {RESTART|reiniciar} --> Crea un link sobre la palabra "reiniciar" que reinicia el juego
// {TEXTPIC|ppe.jpg} --> Incluye la imagen ppe.jpg--  > ojo, la imagen llegar?tal cual (txtpaws no la convierte) por lo que no es ni siquiera necesario hacer el #define
// {HTML|<table border=0></table>} --> Mete el HTML tal cual  *** NO DOCUMENTAR **
// {FLAG|38} --> Mete el valor del flag. Ojo, hay que poner el flag en numero, no vale con txtpaws