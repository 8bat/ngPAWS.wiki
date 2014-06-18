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

When ngPAWS receives an player order like "break the glass" will parse it, and obtain VERB is "break" and noun is "glass", then it will check the response table (PRO 0) from up to down until it founds an entry matching that verb/noun, and then start running it.

Just after the noun/verb pair, the [condacts](condacts) start.

### The condacts

The ngPAWS condacts (conditions and actions) are a way for you to be able to perform actions under certain conditions. In the sample above the ngPAWS runtime will check if the player is AT the greenhouse, and if so, will WRITE the text "You hit the glass and it breaks into pieces.", then the condact DONE tells ngPAWS that it should stop looking for more matching entries.

There are many condacts and you can check the section at the quick reference related to them, but we suggest you to hold on and start learning them when you get to the tutorials, as it's much easier to learn them using them than reading the whole list (ans retain only a few of them in your memory).

Important: the entries in the response table may contain a verb and a noun, just a verb, or just a noun. If an entry only has a verb, the ngPAWS engine will run that entry no matter which noun is in the player order, even if there is no noun at all. For instance:

```
CRY _ 
 WRITELN "You hopeless cry."
 DONE

_ BANANA
 WRITELN "Hmmmm... you love bananas, you hope you would have some of them handy."
 DONE
```

First entry will work if the player writes "CRY", but also f he/she writes "CRY LOUD" or even "CRY BANANA" (though it doesn't make sense). The second entry will work if the player writes "OPEN BANANA", "BANANA" or even "CRY BANANA".

Note: as you see you allways have to specify verb and noun for an entry, if one of them is nor required you ut an underscore in place.

### Sharp condition condacts

For every condition condact like the one above (AT) there is another one with a trailing sharp sign (#). When using the sharp sign you are telling ngPAWS that the condition only affects next condact, and not the whole entry. So the following code will not display any text if fCount=0

```
NOTZERO fCount
WRITE "TEXT 1"
WRITE "TEXT 2"
```

But this one will display "TEXT 2"

```
NOTZERO# fCount
WRITE "TEXT 1"
WRITE "TEXT 2"
```


[Go to next chapter: Unattended events] (Unattended events)