**RAMLOAD flagno**

This action is the counterpart of [[RAMSAVE]] and allows the saved buffer to be restored.  

The flagno value is due to backwards compatibility, but its legacy functionality is not applied/supported. If you don't want to worry about this functionality being ever supported and breaking your game compatibility, just use  "RAMLOAD 255" allways, what would only fail if the number of flags is increased also.

