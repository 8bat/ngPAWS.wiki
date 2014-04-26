In any message in ngPAWS, wether is an object text, location text, message, texts made by [WRITE](WRITE)condact, etc. you can add sequence tags. A sequence tag is a group of special characters that when are about to be printed will be changed into something else.

For instance, we only have a message for taking an object ("You take ") so in order to use that message for any object the message is actually defined as "You take {OREF}", and when is about to be printed that {OREF} is replaced by the description of the object referenced by the current player order.

Please see below for the list of sequence tags avaliable. Sequence tags can be nested, check below the table to understand what that means.

