**EXITS locno mesno**

EXITS is a powerful condact, a bit complicated to set up, but easy to use in the end.

EXITS prints a list of exits from current location.

In order for that to be possible, exits requires that some messages are created in the message table:

* Message messno must be a text like “Exits:” or "You can go"
* Message mesno+1 something  “I can't see any exits.”
* From message A mesno+2 and above, one text for each direction verb (north, south, etc.)

Exits uses [system messages](System-messages) 46, 47 and 48 to build a sentence like “Visible exits: north and up.”

Note: [the start database](The-start-database) that comes with ngPAWS already has EXITS set up, so you don't really need to worry about it too much.
