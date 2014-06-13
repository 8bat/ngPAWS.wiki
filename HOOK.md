**HOOK "string"**

Calls to the code hook with parameter string. This is a powerful action that relies in external libraries. A ngPAWS author will rarely use it, though it can be found in the start database.

The library author can modify the done_flag variable to determine if after executing hook the calling process should finish or not, this can be done by directly setting it (done_flag=true) or calling the ACCdone() condact.





**See also:**

* [Hooks](hooks)

