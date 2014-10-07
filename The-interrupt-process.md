The interrupt process is a process as any other, with just one difference: it's run every 50 milliseconds, no matter what the player is doing.

Any user process you decide can be the interrupt process, but only one of them. To mark the interrupt process just add "INT" after thre /PRO section, that is, if you want process 4 to be the interrupt process, then modify the game database so instead of 

```/PRO 4```

you write

```/PRO 4 INT```

Common uses of interrupt process are:

* Changing music, play sfx, etc. based on randomness and player location
* Making animated location images by using [PICTUREAT](PICTUREAT) condact, though this feature have probably been superseeded by the ability of using GIF animations.
* Making events happen depending on time, not on turns.

