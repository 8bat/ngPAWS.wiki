So I was a PAWS author, what should I know before starting using ngPAWS?

Here are some bulletpoints:


1. In general, you don't need to use messages, you just use [WRITE](WRITE) and [WRITELN](WRITELN) condacts. You can use [sequence tags](sequence tags) in those texts (also in messages, location texts and object texts) to make them be partially variable. For instance you can make the text for a lantern be "a {FLAG|100}% charged lantern", and the text displayed would be "a 50% charged lantern" when flag 100 value is 50.

2. You don't need to note down flag numbers, objects numbers, etc. so you can remember which flag is used to mark that the player killed the dragon, or if object 4 is the sword or the lamp. Just use [txtpaws](txtpaws) constants to make ngpaws know which flags is which number and then use those constants:

```
#define flg fDragonIsDead 100
#define loc lDragonslair 4
...
...
...
KILL DRAGON
 AT lDragonsLair
 NOZTERO fDragonIsDead
 WRITELN "The Dragon is already dead."
 DONE

```

3. You can add a picture to a location just by adding it to the dat folder (a jpg, png or gif file) and defining it as pic in the definitions section.

```
#define pic DragonsLair.png 4
```

4. Object 0 is not a source of light. If you want it to be, assign the aLight attribute in the Objects Data section (ODT). 

5.  There are much more [object attributes](object attributes) in ngpaws than in PAWS. The original ones (container, wearable) are still there though.

6. There are many new [condacts](condacts).

7. The start database is huge compared with the PAWS one, providing default responses for many actions.

8. You can create a new process and mark it as "interrupt". That will make that process to be executed every 40 milliseconds, allowing you to do things in background (like playing music, making location graphics change, making real time events happen, etc.)

9. ngpaws allows you to use some kind of "structured code" by using [sharp condacts](sharp condacts), [colon condacts](colon condacts) and [code blocks](code blocks).

10. ngpaws is not expanded using EXTERN to run Z80 machine code. It uses javascript instead, if you know how to use it. Also, ngpaws can be extended by [creating your own condacts](Creating your own condacts) or [expanding ngPAWS libraries](Expanding ngPAWS libraries).



