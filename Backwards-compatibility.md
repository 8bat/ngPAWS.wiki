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
||50|FLAG_DOALL_LOC|YES||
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