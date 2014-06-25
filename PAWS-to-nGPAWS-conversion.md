Some bulletpoints first:

* Original PAWS used only 5 characters per word for word recognition, while Superglus/ngPAWS use 10.

* Some old ZX Spectrum games ran out of user messages, and programmers used system messages instead. PAW PC and Superglus added more system messages to the original ZX Spectrum PAWS, and now some old ZX Spectrum games are using for user purposes some system messages that are reserved in PAW PC, Superglus or ngPAWS.

* PAWS did not support as many object attributes as ngPAWS does, thus everything that affect the old attributes may be a cause of conflict. For instance, the way the flags 57 and 57 work now is different, so every access to those flags should be double-checked.

* PAWS didn't have an specific attribute for light objects, just made object #0 be a light object by default. In ngPAWS object #0 will be light object if it has the attribute aLight set only.

* Some condacts do nothing now as they make no sense in the web/ngpaws context, specially all that were directly related with screen control (PROTECT, SAVEAT, BACKAT) or colors (INK, PAPER, BORDER, etc.). Also there are some condacts that don't work cause other reasons or have changed their parameters (BEEP). Yo have all that information in the [Backwards compatibility](Backwards compatibility) page. 

* Please notice that when porting a PAWS game directly to ngPAWS, the ngPAWS base database will not be included, so the default answers for many player orders will just not be there, and the game may result a bit annoying for people used to recent games (too many "I can't do that" messages). That may be solved by merging the original game with the ngPAWS start database, but of course that is another challenge. 

### Step by step conversion

* **Required tools**

Get inPAWS (http://inpaws.speccy.org/Descargas.html) (page is in spanish, but tool is in english)

* **PAWS game format**

We will need the game in any format inPAWS can read (i.e. SNA snapshot)

* **Converting to inPAWS**

With inpaws executable file and the sna file in the same folder, let's run:

`inpaws e file.sna -o file.inp`

We will get a file named "file.inp".

* **Fixing strange characters** (for non english adventures)

If our game is not english, we will find a problem with accented vowels and other special symbols (like spanish Ñ or french Ç). That happens cause the ZX Spectrum didn't have accented characters, and PAWS used a different set of characters to replace them. For most spanish games adding the following code at the beginning of file.inp will do the trick, if it doesn't work for you review the code and make the changes needed:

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

* **Fixing Vocabulary**

As PAWS only recognized 5 characters per word, but ngPAWS does recognize 10, we need to fix the vocabulary. To do so, follow these bullet points:

* Don't fix the words except that it's needed, just add the long version as synonyms. That's because some times the short version is used also in the processes, and if you replace the short version with the long one, then you will have to patch the processes too. For instance in the processes you maye find "ADVERB SLOWL", so if you replace SLOWL with SLOWLY then you will have to fix the process also "ADVERB SLOWLY", if you just add SLOWLY as SLOWL synomyn, then you don't have to worry about processes.

* If you are fixing a spanish game, or any other language where orders verb conjugation differ in imperative and infinitive, make sure you add both (for instance for spanish EMPUJ you need to add EMPUJAR but also EMPUJA).

* If you are not completely sure about a word (5 characters is not enough for you to recognize the word) try to find it in the input file, probably there will be a reference to it somewhere in the code. Also, check the word type (probably knowing if it's a verb or a noun will help)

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