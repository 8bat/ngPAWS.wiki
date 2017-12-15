As for the condacts, ngPAWS allows the author to add new libraries that allow new features in your games, or that work as support libraries for new condacts.

To create a new library, just create a new file in the jsl folder (whether the ngpaws one or a local jsl folder in your game folder), named as you prefer, with .jsp extension (javascript plugin).

Lets check this sample:

```
//LIB sample


function dumb()
{

}
```

As you see, the file starts with //LIB followed by library name (which is actually irrelevant), and then you can add one or more functions to be used by your own plugin condacts.

Some condacts require saving data in the "savegame" files. If that is your case, maybe you want to add a library that handles that, or include it in the condact plugin file.

