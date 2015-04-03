Javascript interpreter is single-threaded, what means you cannot do anything in parallel. Also, is an event-guided programming language.

When implementing ANYKEY condact, that single-threading limitation was an issue: in a multi-threaded language you would start a loop whose exit condition is "until key is pressed", and in parallel, you would be checking if a key is pressed. With javascript you cannot do that, cause when you enter the loop you are traped inside, and the only way to detect a key has been pressed is attending an event, that as you are inside the loop, will never come.

Same issue was present in PAUSE and GETKEY condacts.

To solve that, ngPAWS compiles ANYKEY condacts in a different way: normally each condact in a process/response table is executed after the previous one, but with ANYKEY this is what happens:

If we have code like

```
_ _ 
 WRITELN "This text appears before ANYKEY"
 ANYKEY
 WRITELN "This text appears after ANYKEY"
```

ngpaws will translate it to something like this in javascript:

```
ACCwriteln("This text appears before ANYKEY");
ACCanykey()
function waitKey00001()
{
  ACCwriteln("This text appears before ANYKEY");
}
waitKey(waitKey00001);
done()
```

Basically the firt orer is executed, then the anykey order is executed (what basically sets a flag telling ngPAWS its in a _anykey_ pause, and then a function with the code contained after the ANYKEY condact until the end of the entry is built. That code is not executed, cause it's inside a function.

After that the internal action waitKey is executed, what hides the input zone, shows a transparent layer over the whole game so no clicks can be made in the game window (including hyperlinks), and saves the parameter (waitKEY00001) in an internal var called anykey_callback_function.

Then a done() is executed, despite the fact there were no DONE in the first entry, so **no entries after the one with ANYKEY are executed**.

When that is done, the player cannot type orders (input is hidden) nor click hyperlinks, so only thing possible is pressing a key. When that happens, ngPAWS calls the stored callback function, and is in that very moment when `ACCwriteln("This text appears before ANYKEY")` is executed.

If we put several ANYKEYs:

```
_ _
 WRITELN "1"
 ANYKEY
 WRITELN "2"
 ANYKEY
 WRITELN "3"
```

the code is like this:

```
ACCwriteln("1");
ACCanykey();
function waitKey000001()
{
   ACCwriteln("2");
   function waitKey000002()
   {
     ACCwriteln("3");  
   }
   waitKey(waitKey000002);
}
waitKey(waitKey000001);
done();
```

As you see the callback functions are nested, and when the first one is executed, then another callback funcion is created and set as next callback function.

### Problems with this solution

This solution doesn't work as in original PAW/Superglús, and you have to take that in mind if you are going to use ANYKEY in some way. 

* If you execute ANYKEY no entries in the process after that ANYKEY will be executed. As ANYKEY is usually used in between text output this is usually not very important, but it may be important if you use GETKEY, for instance this won't work:

```
_ _
 WRITELN "Press A or B"
 GETKEY 100

_ _
 EQ 100 65 ; A
 WRITELN "You pressed A"

_ _
 EQ 100 66 ; B
 WRITELN "You pressed B"
```

It can be solved like this:

```
_ _
 WRITELN "Pulsa A o B"
 PROCESS 10

_ _
 EQ 100 65 ; A
 WRITELN "Pulsaste A"

_ _
 EQ 100 66 ; B
 WRITELN "Pulsaste B"

```

And Process 10 will just contain:

```
_ _ 
 GETKEY 100
```

Also, PAUSE condact is implemented in a similar way, though in this case the callback function is called by a timer event when time has passed, instead of keydown event when key is pressed, but in the end, no othe entry after the PAUSE condact will be executed, just the callback function with the condacts in the same entry after the PAUSE condact.

Same happens with ASK condact.

### BLOCK and SOFTBLOCK

Basically these two new condacts work like the others, but in this case there is no implicit callback function, When a key is pressed, ngPAWS will execute the process explicitly provided by the author.
