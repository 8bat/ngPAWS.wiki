Some bulletpoints first:

* Original PAWS used only 5 characters per word for word recognition, while Superglus/ngPAWS use 10.

* Some old ZX Spectrum games ran out of messages, and programmer used system messages instead. PAW PC and Superglus added more system messages to the original ZX Spectrum PAWS, and now some old ZX Spectrum games are using for user purposes some system messages that are reserver in PAW PC, Superglus or ngPAWS.

* PAWS did not support as many object attributes as ngPAWS does, thus everything that affect the old attributes may be a cause of conflict. For instance, the way the flags 57 and 57 work now is different, so every access to those flags should be double-checked.

* Some condacts do nothing now as they make no sense in the web/ngpaws context, specially all that were directly related with screen control (PROTECT, SAVEAT, BACKAT) or colors (INK, PAPER, BORDER, etc.). Also there are some condacts that don't work cause other reasons (as ANYKEY) or have changed their parameters (BEEP). Yo have all that information in the [Backwards compatibility](Backwards compatibility) page.

* Please notice that when porting a PAWS game directly to ngPAWS, the ngPAWS base database will not be included, so the default answers for many player order will be missing, and the game may result a bit annoying for people used to recent games (too many "I can't do that." messages). That may be solved by merging the original game with the ngPAWS start database, but of course that is another challenge.

### Step by step conversion

1. **Required tools**

Get inPAWS (http://inpaws.speccy.org/Descargas.html)

2. **PAWS game format**

We will need the game in any format inPAWS can read (i.e. SNA snapshot)

3. **Converting to inPAWS**

With inpaws executable file and the sna file in the same folder, let's run:

`inpaws e file.sna -o file.inp`

We will get a file named "file.inp".

4. **Fixing strange characters** (for non english adventures)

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

5. **Fixing Vocabulary**

As PAWS only recognized 5 characters per word, but ngPAWS does recognize 10, we need to fix the vocabulary. To do so, follow these bullet points:

* Don't fix the words except that it's needed, just add the long version as synonyms. That's because some times the short version is used also in the processes, and if you replace the short version with the long one, then you will have to patch the processes too.

So if you have 

`LAUNC  128 verb`

don't change it to:

`LAUNCH  128 verb`

but to 

```
LAUNC  128 verb
LAUNCH  128 verb
```

