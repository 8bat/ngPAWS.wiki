If you have not read [sharp condacts](sharp condacts) first, please do now.

Colon condacts are condition codacts modifed with colon sufix:

`NOTZERO:`

You can use them the same whay you use [sharp condacts](sharp condacts) but instead of allowing/impeding the execution of next condact, they will allow/impede the execution of all condacts until the block end mark is found.

See this example:

```
CARRIED: oKey
WRITE "You are carrying a key"
WRITE "And it's shiny"
SET fShinyKeySeen
<<
```

If the key is carried all condacts after the CARRIED: condact and before the block end mark (<<) will be executed, otherwise, execution continues after the mark.

* What if I forget to close a block with the mark?

Don't worry, ngPAWS will close any active block when the current entry finishes.

* Can I nest blocks?

Yes, you can.