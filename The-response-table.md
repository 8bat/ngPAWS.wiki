In order to provide responses to the player, you will need to add them to the response table (/PRO 0 in the database file). 

If you use the start database, you will find there are a lot of data in that section already, that is cause the start database already includes responses for most common actions (take, drop, open, jump, listen, break, etc.).Of course those default responses are generic, and probably you may need to change them for some games/stories. For instance the default response for "attack" (anything/body) is "violence no solution", but if your game is about a warrior that have to kill several goblins, then probably you won't like that default response.

For the time being, lets open the default database in our favorite editor and find the position within the "PRO 0" section where you can see:

`;  ********************* [[[  Place your own responses here  ]]] *********************`

Just below that point, you can add your responses.

But how? Ok, look at this code:

```
BREAK GLASS
 AT lGreenHouse
 WRITELN "You hit the glass and it breaks into pieces."
 DONE
```