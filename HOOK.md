**HOOK "string"**

Calls to the code hook with parameter string. This is a powerful action that relies in external libraries. A ngPAWS author will rarely use it, though it can be found in the start database.

The library author can return true if ececuting the next order is needed, that would make something like the following code finish execution of response table if the hook returns true:

```
_ _
 HOOK "WHATEVER"
 DONE
```



**See also:**

* [Hooks](hooks)

