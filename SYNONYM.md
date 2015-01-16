**SYNONYM verb noun**

Replaces the current sentence with the specified by verb noun. Useful for creating SYNONYM sentences rather than synonym words:

Example:

```
INSERT COIN 
 SYNONYM PLAY ARCADE

PRESS START 
 SYNONYM PLAY ARCADE

PLAY ARCADE
 AT lArcadeMachineCorner
 ....
 DONE

```

That example will work either if player types "PLAY ARCADE", "PRESS START" or "INSERT COIN".

Some people would prefer to type that code like this:

```
INSERT COIN SYNONYM PLAY ARCADE
PRESS START SYNONYM PLAY ARCADE
PLAY ARCADE
 AT lArcadeMachineCorner
 ....
 DONE

```
