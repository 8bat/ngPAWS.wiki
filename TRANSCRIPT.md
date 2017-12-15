**TRANSCRIPT** value

ngPAWS stores all text typed and responses in a transcript buffer. when the TRANSCRIPT condact is executed the buffer is shown so the player can copy contents. 

Transcripts are useful for beta testing as beta testers can send the transcript to authors.

The "value" parameter is a legacy parameter that have no use now, just let it be 0 or 1, it doesn't matter.

Beta testers can add comments to the transcript file by typing orders starting with sharp sign (#). So they can do something like this:

```
You can see a carpet.
>TAKE CARPET
You can't take that.
>#It would be nice to be told why I cannot take the carpet.
>
```
As you notice the game does not reply to that command starting by sharp sign, it only goes to transcript file, no turn passes, nothing happens in the game.

