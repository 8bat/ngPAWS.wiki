### Sometimes things just happen

I mean, sun raises, it rains, and meteors fall. In a text adventure things just happens as well, no matter what the player does. To handle such events, ngPAWS uses process 2 (/PRO 2 in the database file). 

Process 2 is like process 0, and is check after every player order, even if a [DONE](DONE) accion was run. It's function was created in order to make things happens every player turn (or at least decide if something may happen). Usually entries in process 2 don't have any verb/noun, so two underscores appear. Let's see one example, let's say we have this in /PRO 2 section:

```
_ _
 AT lStrawberryFields
 CHANCE 1
 WRITE "You see a shooting star fall..."
 
```

Notice that we added a new condact: [CHANCE](CHANCE). This condition is not based in a fixed information (like AT, that is true if we are at a given location) but on randomness. That will succed with a 1% chance.
So after every player order, that entry would be run and if the player is at lStrawberyyFields location, and chances odds say it should happen, then the text will be shown (think on CHANCE as picking a ball from a urn that contains 100 balls, and pick just the ball with number 1).

### Players affect the environment

Well, sometimes things just happen, and other times players make them happen and affect the environment forever (well, until game is restarted at least). For instance if the player broke the glass, then the glass is broken. Process 1 is the place to print some texts that will change the location description. For instance if the greenhouse description was "You are at the greenhouse.", probably you would want to show that the  glass is broken somehow when it happens.

For the time being we won't go into checking if that happend or not, but this is the way to print it.

In the /PRO 1 section:

```
_ _ 
 AT lGreenHouse
 WRITE "You can see a broken glass laying on the floor."
```

Then every time the greenhouse description is printed, that text is printed just after. That happens cause process 1 is run just after describing every location, and is very handy to add text to location description texts.

### User processes

Apart of process 1 and 2, the author can create new process, just adding new sections to the database file (/PRO 3, /PRO 4, etc.). Usually these process are used to organize your responses better, by putting all the responses for a given topic together. You can use condact [PROCESS](PROCESS), so you just can "call" one process from another. For instance you can put in the reponse table this:


```
_ BANANA
 PROCESS 3
```

And then add some entries in process 3 regarding the banana:

```
EAT BANANA
 WRITE "Great taste!"
 DONE

THROW BANANA
 WRITE "That could be dangerous."
 DOE
```

### Summary

So we have process 1, that is run after location description, we have process 2, that is run after every turn, and we have process 0 (response table, run after player's input). Also, we can create our own processes.


To clarify how everything happens in ngPAWS, have a look at next chapter.

[Go to next Chapter: The main loop] (The main loop)