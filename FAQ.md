Ehmmm... well... no questions yet for ngPAWS, so please see below the questions made for Superglús, that must be more or less the same:

### How to add a location graphic?

At the beginning of you game database write the following to assign picForest.jpg to location 7:

`##define pic picForest.jpg 7`


### My game displays a lot of carriage returns after a message/object description/location description.

Check the location/message/object text and make sure the next message/object/location is just after the first one, without any empty space.

Wrong:
```
\7
First location text



\8
Second location text
```

Right:
Wrong:
```
\7
First location text
\8
Second location text
```

The reason behind is ngPAWS allows multiline message texts, object/locations descriptions, so if you add carriage returns to the description, then they will be displayed.


### How many locations, flags, connections, objects... are supported by ngPAWS?

For compatibility reasons ngPAWS does as PAWS, but in case you need more of any of these just ask, it's quite easy to change these limits:

* Locations: 252 (252,253, 254 and 255 cannot be used as locations) 
* Messages: 2^32
* System messages: 2^32
* Messages created by [WRITE](WRITE) or [WRITELN](WRITELN) : 2^32
* Words: 255 per each type of word (nouns, verbs, prepositions, etc.)
* Objects: 255

### Can a PAWS game be converted to ngPAWS game?

Check this: [PAWS to nGPAWS conversion](PAWS to nGPAWS conversion)

### Are you going to create a linux GUI?

Maybe.

