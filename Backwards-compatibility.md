ngPAWS is a fork of Superglus, a PAWS clone with extensions tha was forked from Paguaglus, a pure PAW clone. During the years and due to different platforms and features, the compatibility with original PAWS or even Superglus is not 100%. Please see below notes about backwards compatibility.

Please also notice that:

* Original PAWS used only 5 characters per word for word recognition, while Superglus/ngPAWS use 10.
* Some old ZX Spectrum games ran out of messages, and uses system messages instead. PAW PC and Superglus added more system messages to the original ZX Spectrum PAWS, and now some old ZX Spectrum games are using for user purposes some system messages that are reserver in PAW PC, Superglus or ngPAWS.

### Flag backwards compatibility

|PAW FLAG|FUNCTION|STATUS|NOTES|
|------|------|-------|-------|
|0|FLAG_LIGHT|Supported||
|1|FLAG_OBJECTS_CARRIED_COUNT|Supported||
|2|FLAG_AUTODEC2|Supported||
|3|FLAG_AUTODEC3|Supported||
|4|FLAG_AUTODEC4|See notes|Decremented when is dark a all light objects absent|
|5|FLAG_AUTODEC5|Supported||
|6|FLAG_AUTODEC6|Supported||
|7|FLAG_AUTODEC7|Supported||
|8|FLAG_AUTODEC8|Supported||
|9|"FLAG_AUTODEC9|"|Supported||
|10|"FLAG_AUTODEC10|"|See notes|Decremented when is dark a all light objects absent|
|29|FLAG_PICTURE_SETTINGS|Not supported||
|30|FLAG_SCORE|Supported||
|31|FLAG_TURNS_LOW|Supported||
|32|FLAG_TURNS_HIGH|Supported||
|33|FLAG_VERB|Supported||
|34|FLAG_NOUN1|Supported||
|35|FLAG_ADJECT1|Supported||
|36|FLAG_ADVERB|Supported||
|37|FLAG_MAXOBJECTS_CARRIED|Supported||
|38|FLAG_LOCATION|Supported||
|39|FLAG_TOPLINE|Not supported||
|40|FLAG_MODE|Not supported||
|41|FLAG_PROTECT|Not supported||
|42|FLAG_PROMPT|Not supported||
|43|FLAG_PREP|Supported||
|44|FLAG_NOUN2|Supported||
|45|FLAG_ADJECT2|Supported||
|46|FLAG_PRONOUN|Supported||
|47|FLAG_PRONOUN_ADJECT|Supported||
|48|FLAG_TIMEOUT_LENGTH|Supported||
|49|FLAG_TIMEOUT_SETTINGS|See notes|Only bit 0 and 7 are supported|
||50|FLAG_DOALL_LOC|Supported||
|51|FLAG_REFERRED_OBJECT|Supported||
|52|FLAG_MAXWEIGHT_CARRIED|Supported||
|53|FLAG_OBJECT_LIST_FORMAT|See notes|Bit 7 and 6 work the same, bit 5 now works like bit 7 but for LISNPC condact|
|54|FLAG_REFERRED_OBJECT_LOCATION|Supported||
|55|FLAG_REFERRED_OBJECT_WEIGHT|Supported||
|56|FLAG_REFERRED_OBJECT_LOW_ATTRIBUTES|See notes|Contains 32 lower object attributes instead of wether object is wearable |
|57|FLAG_REFERRED_OBJECT_HIGH_ATTRIBUTES|See notes|Contains 32 higher object attributes instead of wether object is container|

|Superglus FLAG|FUNCTION|STATUS|NOTES|
|------|------|-------|-------|
|11|FLAG_ESCAPE|See notes|Used by OBJFound and OBJNOTFOUND but not used anymore by sequence tags|
|12|FLAG_PARSER_SETTINGS|Supported||