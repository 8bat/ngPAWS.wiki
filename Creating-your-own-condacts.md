To create your own condacts you will need:

1. To know how to program in javascript
2. To know what functions ngPAWS provides you (if you need to interact with objects, locatios, etc.

To create a new condact, just create a new file in the jsl folder, named after the condact, with .jsp extension (javascript plugin). Lets check this sample:

```
//CND SAMPLECONDACT A 0 0 0 0

function ACCsamplecondact()
{
   // Do something here
}
```

Firs line is the header, it should be a javascript comment line with double slash, followed by the CND characters. Just after that, in capital letters, the condact name again, then if the condact is an action, the A character, and if it's a condition, the C character. Finally three values for the parameter types and one last value, always zero, as finalizer. Parameter type 0 means "no parameter".

After the header, a function whose name starts by ACC if condact is action and CND if condact is condition, plus the condact name, this case in lowecase. If condact is a condition it should return true or false.

In the sample above we have a condact that does nothing and has no parameters. Let's see one more complicated:

```
//CND ADDSUM A 1 2 2 0

function ACCaddsum(flagno, value1, value2)
{
 setFlag(flagno, value1+value2)
}
```

In this case the sum of value1 and value2 is stored in flag flagno.

These are the different types for the parameters. Shoud you have any questions, please check other plugin condacts and even the standard condacts found at condacts.js

|Type| Function|
|---|----|
|0 | no parameter|
|1 | flagno|
|2 | value |
|3 |percent|
|4 |objno|
|5 |mesno|
|6|sysno|
|7|procno|
|8|locno|
|9|locno+|
|10|adjective|
|11|adverb|
|12|preposition|
|13|noun|
|14|string|

Important notes:

* The whole condact file is added to the game, if you ned global vars, auxiliary functions os whatever, you can add them before or after the condact function, but header must always be first line.
* When using the condacts, try to use the standar function provided by runtime.js (see below)
* Try not to make the condacts CPU intensive.
* If your condacts contain data (global vars) that needs to preserved in a savegame, please check the [hooks] (Hooks) section.

### Useful functions

