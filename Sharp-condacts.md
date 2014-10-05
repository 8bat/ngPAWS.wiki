All condition condacts can be modified by adding a sharp (#) sign as suffix (i.e. NOTZERO# instead of NOTZERO).

When a condition is modified by the sharp sign and the condition fails, it wont break the entry execution, but only will make the engine skip next condact.

For instace, this code will write the text "There is a lock" if you are not carrying the key, and the text "You are carrying the key. There is a lock" in case you are carrying it. If the CARRIED condact wouldn't have the sharp modifier then no text would be printed if the key is not carried.

```
CARRIED# oKey
WRITE "You are carrying the key."
WRITE "There is a lock"
```

You can also write this code like this, what is probably clearer:

```
CARRIED# oKey WRITE "You are carrying the key."
WRITE "There is a lock"
```

Cause it is as _if key carried then write "...._

In this example "There is  lock" will be allways printed, no matter if the key is carried or not, but "You are carrying the key" will only be printed if key is carried.

### Notes
* Sharp codacts can be queued one after the other so all the sharp condacts have to succeed in order for the action afterwards to be executed:

```
CARRIED# oKey
ZERO# fLocked
WRITE "You are carrying the key."
WRITE "There is a lock"
```

It's like _if key is carried then if flag fLocked is zero then write "...._

Written the other way:

```
CARRIED# oKey ZERO# fLocked WRITE "You are carrying the key."
WRITE "There is a lock"
```
* What if I want to execute serveral actions if the condition(s) succeeed?

Then you can do it like this:

```
CARRIED# oKey WRITE  "You are carrying the key."
CARRIED# oKey WRITE "And it looks shiny."
CARRIED# oKey SET fShinyKeySeen
WRITE "There is a lock"
```

or you can use [code blocks](code blocks) together with condition condacts.


**See also:**

[colon condacts](colon condacts)
