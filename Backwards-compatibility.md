ngPAWS is a fork of Superglus, a PAWS clone with extensions tha was forked from Paguaglus, a pure PAW clone. During the years and due to different platforms and features, the compatibility with original PAWS or even Superglus is not 100%. Please see below notes about backwards compatibility.

Please also notice that:

* Original PAWS used only 5 characters per word for word recognition, while Superglus/ngPAWS use 10.
* Some old ZX Spectrum games ran out of messages, and uses system messages instead. PAW PC and Superglus added more system messages to the original ZX Spectrum PAWS, and now some old ZX Spectrum games are using for user purposes some system messages that are reserver in PAW PC, Superglus or ngPAWS.

### System flags backwards compatibility
|PAW FLAG|FUNCTION|SUPPORTED|NOTES|
|------|------|-------|-------|
|0|FLAG_LIGHT|YES||
|1|FLAG_OBJECTS_CARRIED_COUNT|YES||
|2|FLAG_AUTODEC2|YES||
|3|FLAG_AUTODEC3|YES||
|4|FLAG_AUTODEC4|See notes|Decremented when is dark a all light objects absent|
|5|FLAG_AUTODEC5|YES||
|6|FLAG_AUTODEC6|YES||
|7|FLAG_AUTODEC7|YES||
|8|FLAG_AUTODEC8|YES||
|9|FLAG_AUTODEC9|YES||
|10|FLAG_AUTODEC10|See notes|Decremented when is dark a all light objects absent|
|29|FLAG_PICTURE_SETTINGS|NO||
|30|FLAG_SCORE|YES||
|31|FLAG_TURNS_LOW|YES||
|32|FLAG_TURNS_HIGH|YES||
|33|FLAG_VERB|YES||
|34|FLAG_NOUN1|YES||
|35|FLAG_ADJECT1|YES||
|36|FLAG_ADVERB|YES||
|37|FLAG_MAXOBJECTS_CARRIED|YES||
|38|FLAG_LOCATION|YES||
|39|FLAG_TOPLINE|NO||
|40|FLAG_MODE|NO||
|41|FLAG_PROTECT|NO||
|42|FLAG_PROMPT|NO||
|43|FLAG_PREP|YES||
|44|FLAG_NOUN2|YES||
|45|FLAG_ADJECT2|YES||
|46|FLAG_PRONOUN|YES||
|47|FLAG_PRONOUN_ADJECT|YES||
|48|FLAG_TIMEOUT_LENGTH|YES||
|49|FLAG_TIMEOUT_SETTINGS|See notes|Only bit 0 and 7 are YES|
|50|FLAG_DOALL_LOC|YES||
|51|FLAG_REFERRED_OBJECT|YES||
|52|FLAG_MAXWEIGHT_CARRIED|YES||
|53|FLAG_OBJECT_LIST_FORMAT|See notes|Bit 7 and 6 work the same, bit 5 now works like bit 7 but for LISNPC condact|
|54|FLAG_REFERRED_OBJECT_LOCATION|YES||
|55|FLAG_REFERRED_OBJECT_WEIGHT|YES||
|56|FLAG_REFERRED_OBJECT_LOW_ATTRIBUTES|See notes|Contains 32 lower object attributes instead of wether object is wearable |
|57|FLAG_REFERRED_OBJECT_HIGH_ATTRIBUTES|See notes|Contains 32 higher object attributes instead of wether object is container|

|Superglus FLAG|FUNCTION|SUPPORTED|NOTES|
|------|------|-------|-------|
|11|FLAG_ESCAPE|See notes|Used by OBJFound and OBJNOTFOUND but not used anymore by sequence tags|
|12|FLAG_PARSER_SETTINGS|YES||


### Condacts compatibiliy

|PAW Condacts|SUPPORTED|NOTES|
|-----------|-----------|----------|
|[AT] (AT)|YES||
|[NOTAT] (NOTAT)|YES||
|[ATGT] (ATGT)|YES||
|[ATLT] (ATLT)|YES||
|[PRESENT] (PRESENT)|YES||
|[ABSENT] (ABSENT)|YES||
|[WORN] (WORN)|YES||
|[NOTWORN] (NOTWORN)|YES||
|[CARRIED] (CARRIED)|YES||
|[NOTCARR] (NOTCARR)|YES||
|[CHANCE] (CHANCE)|YES||
|[ZERO] (ZERO)|YES||
|[NOTZERO] (NOTZERO)|YES||
|[EQ] (EQ)|YES||
|[GT] (GT)|YES||
|[LT] (LT)|YES||
|[ADJECT1] (ADJECT1)|YES||
|[ADVERB] (ADVERB)|YES||
|[INVEN] (INVEN)|YES||
|[DESC] (DESC)|YES||
|[QUIT] (QUIT)|YES||
|[END] (END)|YES||
|[DONE] (DONE)|YES||
|[OK] (OK)|YES||
|[ANYKEY] (ANYKEY)|YES||
|[SAVE] (SAVE)|YES||
|[LOAD] (LOAD)|YES||
|[TURNS] (TURNS)|YES||
|[SCORE] (SCORE)|YES||
|[CLS] (CLS)|YES||
|[DROPALL] (DROPALL)|YES||
|[AUTOG] (AUTOG)|YES||
|[AUTOD] (AUTOD)|YES||
|[AUTOW] (AUTOW)|YES||
|[AUTOR] (AUTOR)|YES||
|[PAUSE] (PAUSE)|See notes|It works as in PAW, but holds he game completely, so even music will stop|
|[TIMEOUT] (TIMEOUT)|YES||
|[GOTO] (GOTO)|YES||
|[MESSAGE] (MESSAGE)|YES||
|[REMOVE] (REMOVE)|YES||
|[GET] (GET)|YES||
|[DROP] (DROP)|YES||
|[WEAR] (WEAR)|YES||
|[DESTROY] (DESTROY)|YES||
|[CREATE] (CREATE)|YES||
|[SWAP] (SWAP)|YES||
|[PLACE] (PLACE)|YES||
|[SET] (SET)|YES||
|[CLEAR] (CLEAR)|YES||
|[PLUS] (PLUS)|YES||
|[MINUS] (MINUS)|YES||
|[LET] (LET)|YES||
|[NEWLINE] (NEWLINE)|YES||
|[PRINT] (PRINT)|YES||
|[SYSMESS] (SYSMESS)|YES||
|[ISAT] (ISAT)|YES||
|[COPYOF] (COPYOF)|YES||
|[COPYOO] (COPYOO)|YES||
|[COPYFO] (COPYFO)|YES||
|[COPYFF] (COPYFF)|YES||
|[LISTOBJ] (LISTOBJ)|YES||
|[EXTERN] (EXTERN)|See notes|Obviously it doesn't call machine code routines, it can call javascript code instead. Syntas has changed.|
|[RAMSAVE] (RAMSAVE)|YES||
|[RAMLOAD] (RAMLOAD)|YES||
|[BEEP] (BEEP)|See notes|It plays sound files now, it has three parameters (channel, resource_id and iterations)|
|[PAPER] (PAPER)|YES|It makes no sense, to be performed by CSS or escape sequences|
|[INK] (INK)|YES|It makes no sense, to be performed by CSS or escape sequences|
|[BORDER] (BORDER)|YES|It makes no sense, border does not exist (except that you create it using HTML/CSS)|
|[PREP] (PREP)|YES||
|[NOUN2] (NOUN2)|YES||
|[ADJECT2] (ADJECT2)|YES||
|[ADD] (ADD)|YES||
|[SUB] (SUB)|YES||
|[PARSE] (PARSE)|YES but still needs test in depth||
|[LISTAT] (LISTAT)|YES||
|[PROCESS] (PROCESS)|YES||
|[SAME] (SAME)|YES||
|[MES] (MES)|YES||
|[CHARSET] (CHARSET)|YES|You can use CSS styles and escape sequences|
|[NOTEQ] (NOTEQ)|YES||
|[NOTSAME] (NOTSAME)|YES||
|[MODE] (MODE)|See notes|Flag 40 is changed, but it's value is ignored (flag use is deprecated).|
|[LINE] (LINE)|YES|It makes no sense in html|
|[TIME] (TIME)|See notes|The flags are updated, but only first value is used. ngPAWS does not produce timeouts on ANYKEY or More..|
|[PICTURE] (PICTURE)|YES||
|[DOALL] (DOALL)|YES||
|[PROMPT] (PROMPT)|See notes|Flag 42 is changed, but it's value is ignored (flag use is deprecated)|
|[GRAPHIC] (GRAPHIC)|See notes|Solo acepta 0-1, y activa o desactiva los graficos en general, no tocando para nada el flag 29|
|[ISNOTAT] (ISNOTAT)|YES||
|[WEIGH] (WEIGH)|YES||
|[PUTIN] (PUTIN)|YES||
|[TAKEOUT] (TAKEOUT)|YES||
|[NEWTEXT] (NEWTEXT)|YES||
|[ABILITY] (ABILITY)|YES||
|[WEIGHT] (WEIGHT)|YES||
|[RANDOM] (RANDOM)|YES||
|[INPUT] (INPUT)|YES|It makes no sense in html|
|[SAVEAT] (SAVEAT)|YES|It makes no sense in html|
|[BACKAT] (BACKAT)|YES|It makes no sense in html|
|[PRINTAT] (PRINTAT)|YES|It makes no sense in html|
|[WHATO] (WHATO)|YES||
|[RESET] (RESET)|YES|For multi part games, I doub't it's ever needed anymore|
|[PUTO] (PUTO)|YES||
|[NOTDONE] (NOTDONE)|YES||
|[AUTOP] (AUTOP)|YES||
|[AUTOT] (AUTOT)|YES||
|[MOVE] (MOVE)|YES||
|[PROTECT] (PROTECT)|YES|It makes no sense in html|


|Superglus Condacts|STATUS|NOTES|
|-----------|-----------|----------|
|[SOUND] (SOUND)|YES||
|[OZERO] (OZERO)|YES||
|[ONOTZERO] (ONOTZERO)|YES||
|[OSET] (OSET)|YES||
|[OCLEAR] (OCLEAR)|YES||
|[ISLIGHT] (ISLIGHT)|YES||
|[ISNOTLIGHT] (ISNOTLIGHT)|YES||
|[DEBUG] (DEBUG)|YES|Just use browser javascript console|
|[WRITE] (WRITE)|YES||
|[TRANSCRIPT] (TRANSCRIPT)|See notes|On progress|
|[VERSION] (VERSION)|YES||
|[WRITE] (WRITE)|YES||
|[WRITELN] (WRITELN)|YES||
|[RESTART] (RESTART)|YES||
|[ATGE] (ATGE)|YES||
|[ATLE] (ATLE)|YES||
|[BCLEAR] (BCLEAR)|YES||
|[BNEG] (BNEG)|YES||
|[BNOTZERO] (BNOTZERO)|YES||
|[BREAK] (BREAK)|YES||
|[BSET] (BSET)|YES||
|[BZERO] (BZERO)|YES||
|[CLEAREXIT] (CLEAREXIT)|YES||
|[DIV] (DIV)|YES||
|[EXITS] (EXITS)|YES||
|[FADEIN] (FADEIN)|YES||
|[GE] (GE)|YES||
|[GETEXIT] (GETEXIT)|YES||
|[HELP] (HELP)|YES||
|[ISMUSIC] (ISMUSIC)|YES||
|[ISNOTMUSIC] (ISNOTMUSIC)|YES||
|[ISNOTSOUND] (ISNOTSOUND)|YES||
|[ISSOUND] (ISSOUND)|YES||
|[LE] (LE)|YES||
|[LOG] (LOG)|YES||
|[MOD] (MOD)|YES||
|[MUL] (MUL)|YES||
|[NPCAT] (NPCAT)|YES||
|[OBJAT] (OBJAT)|YES||
|[OBJFOUND] (OBJFOUND)|YES||
|[OBJNOTFOUND] (OBJNOTFOUND)|YES||
|[ONEG] (ONEG)|YES||
|[PICTUREAT] (PICTUREAT)|YES||
|[RANDOMX] (RANDOMX)|YES||
|[SETEXIT] (SETEXIT)|YES||
|[SETWEIGHT] (SETWEIGHT)|YES||
|[SILENCE] (SILENCE)|YES||
|[TEXTPIC] (TEXTPIC)|YES||
|[VOLUME] (VOLUME)|YES||
|[WHATOX] (WHATOX)|YES||
|[WHATOX2] (WHATOX2)|YES||
|[ZONE] (ZONE)|YES||
|[STRETCH] (STRETCH)|See notes|Pending|
|[RNDWRITE] (RNDWRITE)|YES||
|[RNDWRITELN] (RNDWRITELN)|YES||
|[WINSPLIT] (WINSPLIT)|YES||
|[GETKEY] (GETKEY)|YES||
|[NEW ngPAWS CONDACT] (NEW ngPAWS CONDACT)|STATUS|NOTES|
|[TITLE] (TITLE)|YES||
|[YOUTUBE] (YOUTUBE)|YES||
|[BLOCK] (BLOCK)|YES||
|[COMMAND] (COMMAND)|YES||
|[LOG] (LOG)|YES||


