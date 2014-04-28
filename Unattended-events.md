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

