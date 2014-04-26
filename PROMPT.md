**PROMPT** sysno.

The value of sysno is stored at flag 42.

Notes:

* This is a legacy condact that has been deprecated in ngPAWS. Originally stored the message to be shown before player's input, but that makes no sense in ngPAWS layout. Now it just puts that system message number in flag 42.
Please see below for original logic:




***


> PROMPT sysno.

> Causes System message sysno. to be displayed whenever PAW obtains a command line from the player.  
> A value of 0 (default) will cause PAW to select one of SM2, SM3, SM4 or SM5 in the ratio 
> 30:30:30:10 respectively.  Note this does not affect the prompts displayed by the END or QUIT 
> condacts.