In order to provide responses to the player, you will need to add them to the response table (/PRO 0 in the database file). 

If you use the start database, you will find there are a lot of data in that section already, that is because the start database already includes responses for most common actions (take, drop, open, jump, listen, break, etc.).Of course those default responses are generic, and probably you may need to change them for some games/stories. For instance the default response for "attack" (anything/body) is "violence no solution", but if your game is about a warrior that has to kill several goblins, then probably you won't like that default response.

For the time being, let's open the default database in our favorite editor and find the position within the "PRO 0" section where you can see:

`;  ********************* [[[  Place your own responses here  ]]] *********************`

Just below that point, you can add your responses.

But how? Ok, look at this code:

```
BREAK GLASS
 AT lGreenHouse
 WRITELN "You hit the glass and it breaks into pieces."
 DONE
```

When ngPAWS receives a player order like "break the glass", it will parse it and see the verb is "break" and the noun is "glass", then it will check the response table (PRO 0) from top to bottom until it finds an entry matching that verb/noun, and then start running it.

Just after the noun/verb pair, the [condacts](condacts) start.

### The condacts

The ngPAWS condacts (conditions and actions) are a way for you to be able to perform actions under certain conditions. In the sample above the ngPAWS runtime will check if the player is AT the greenhouse, and if so, will WRITE the text "You hit the glass and it breaks into pieces.", then the condact DONE tells ngPAWS that it should stop looking for more matching entries.

There are many condacts and you can check the section at the quick reference related to them, but we suggest you hold on and start learning them when you get to the tutorials, as it's much easier to learn by using them than by reading the whole list (and retain only a few of them in your memory).

Important: the entries in the response table may contain a verb and a noun, just a verb, or just a noun. If an entry only has a verb, the ngPAWS engine will run that entry no matter which noun is in the player order, even if there is no noun at all. For instance:

```
CRY _ 
 WRITELN "You cry hopelessly."
 DONE

_ BANANA
 WRITELN "Hmmmm... you love bananas, you hope you would have some of them handy."
 DONE
```

The first entry will work if the player writes "CRY", but also f he/she writes "CRY LOUD" or even "CRY BANANA" (though it doesn't make sense). The second entry will work if the player writes "OPEN BANANA", "BANANA" or even "CRY BANANA".

Note: as you see you always have to specify verb and noun for an entry.  If one of them is not required, you put an underscore in its place.


[Go to next chapter: Unattended events](Unattended-events)