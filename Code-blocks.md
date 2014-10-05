A code block is a group of instructions that go together no matter what happens, and it becomes very handy when combined with [sharp condacts](sharp condacts) and [colon condacts](colon condacts).

For instance, in the sharp condacts section we had this sample:

```
CARRIED# oKey WRITE  "You are carrying the key."
CARRIED# oKey WRITE "And it looks shiny."
CARRIED# oKey SET fShinyKeySeen
WRITE "There is a lock"
```

with code blocks you can write it like this:

```
CARRIED# oKey 
{
 WRITE  "You are carrying the key."
 WRITE "And it looks shiny."
 SET fShinyKeySeen
}
WRITE "There is a lock"
```
That is, if the "CARRIED# oKey condition is successful, then all three actions in between the curly brackets are run.

* Please notice if one of the instructions is a normal condition (no sharp, no colon) and fails, then the entry is broken just there.

Combined with colon conditions is even more powerful. See this sample:

```
LET fCount 100
NOTZERO: fCount
{
 PRINT fCount
 NEWLINE
 MINUS fCount 1
}
```

As with colon conditions the contition is evaluated until it becomes false, and after each evaluation the next instruction is executed, as in this case the next instruction is a block, the whole block will be executed. That code above prints numbers from 100 to 0.


