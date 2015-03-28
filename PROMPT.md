**PROMPT** sysno.

The value of sysno is stored at flag 42. ngPAWS will show that system message inside the player input box until he/she types in anything.

If value is 0, then system messages 2, 3, 4 and 5 will be randomly shown with a chance of 30:30:30:10.

If you don't want a message to be shown in the player input box, just create an empty system message (i.e. message 1000):

```
\1000
```

and later, in process 1, in the game start entry (usually "AT 0" entry) add:

```
PROMPT 1000
```