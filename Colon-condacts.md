If you have not read [sharp condacts](sharp condacts) first, please do it first, then read colon condacts details.

Colon condacts are condition codacts modifed with colon sufix:

`NOTZERO:`

You can use them the same whay you use [sharp condacts](sharp condacts) but instead of evaluating the condition once, it will be evaluated until becomes false, during that time, the condact just after the colon condition will be executed. 

See this example:

```
NOTZERO: fCount MINUS fCOunt 1
 PRINT fCount
```

NOTZERO fCount is evaluated, and if successful, then MINUS fCOunt 1 is executed. Then NOTZERO fCount is evaluated, and if successful, then MINUS fCount 1 is executed, etc. Once the fCount value is zero, the condition will fail and PRINT fCount will be executed.

Important: when using colon condacts, make sure the instruction after the conditions will eventually modify the object/flag/location/attribute/etc. checked by the condition in order for it to fail, cause otherwise the game will enter an endless loop and crash. In the example above flag fCount is decremented until it becomes 0, what will eventually happen soon or later.

There is a small chance for this to be useful like this, but you will realize it's power when checking the [code blocks](code blocks) section.

**See also:**

* [sharp condacts](sharp condacts)